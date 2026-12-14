# <img src="images/emoji/KubeVirt_icon.png" style="width:2%"> OpenShift 虚拟化与实践

## 文档说明

OpenShift 虚拟化基于 CNCF 项目 [KubeVirt](https://kubevirt.io/) 构建，此文档基于 Red Hat OpenShift Virtualization 4.18 版本撰写并测试。

## 文档目录

- [ OpenShift 虚拟化与实践](#-openshift-虚拟化与实践)
  - [文档说明](#文档说明)
  - [文档目录](#文档目录)
  - [1. OpenShift 虚拟化相关的 Operator](#1-openshift-虚拟化相关的-operator)
  - [2. OpenShift 虚拟化 Operator 组件](#2-openshift-虚拟化-operator-组件)
    - [2.1 Operator 安装：组件间的时序调用](#21-operator-安装组件间的时序调用)
    - [2.2 Operator 安装：HyperConverged 设计原理](#22-operator-安装hyperconverged-设计原理)
    - [2.3 Operator 安装：组件与资源间关系](#23-operator-安装组件与资源间关系)
  - [3. KubeVirt 顶层视角](#3-kubevirt-顶层视角)
  - [4. OpenShift 虚拟化资源管理](#4-openshift-虚拟化资源管理)
    - [4.1 虚拟机实例类型 \& 虚拟机偏好设置](#41-虚拟机实例类型--虚拟机偏好设置)
    - [4.2 Web 控制台：热插拔的 CPU 与内存](#42-web-控制台热插拔的-cpu-与内存)
    - [4.3 Web 控制台：更改虚拟机实例类型](#43-web-控制台更改虚拟机实例类型)
  - [5. virtctl 命令行使用](#5-virtctl-命令行使用)
    - [5.1 虚拟机信息查询](#51-虚拟机信息查询)
    - [5.2 暴露虚拟机被外部访问](#52-暴露虚拟机被外部访问)
    - [5.3 导出虚拟机](#53-导出虚拟机)
    - [5.4 导入虚拟机](#54-导入虚拟机)
    - [5.5 管理虚拟机快照（snapshot）](#55-管理虚拟机快照snapshot)
    - [5.6 管理虚拟机克隆](#56-管理虚拟机克隆)
    - [5.7 运行临时测试 Pod](#57-运行临时测试-pod)
  - [6. OpenShift 虚拟化的存储](#6-openshift-虚拟化的存储)
    - [6.1 虚拟机磁盘的存在方式](#61-虚拟机磁盘的存在方式)
    - [6.2 OpenShift 集群中默认的 StorageClass 与 BucketClass](#62-openshift-集群中默认的-storageclass-与-bucketclass)
    - [6.3 OpenShift 集群中存在的多种 provisioner](#63-openshift-集群中存在的多种-provisioner)
    - [6.4 各类 provisioner 如何识别 openshift-storage 开头的标识符？](#64-各类-provisioner-如何识别-openshift-storage-开头的标识符)
    - [6.5 更改虚拟机磁盘的存储类（StorageClass）](#65-更改虚拟机磁盘的存储类storageclass)
    - [🧪 6.6 示例：HostPath Provisioner 支持的 hostpath 存储类型](#-66-示例hostpath-provisioner-支持的-hostpath-存储类型)
  - [7. MTV 实现虚拟机迁移至 OpenShift 虚拟化](#7-mtv-实现虚拟机迁移至-openshift-虚拟化)
  - [8. OADP 备份 KubeVirt 虚拟机](#8-oadp-备份-kubevirt-虚拟机)
    - [8.1 OADP 备份机制矩阵](#81-oadp-备份机制矩阵)
    - [8.2 OADP 备份核心概念解析](#82-oadp-备份核心概念解析)
    - [8.3 OADP 实现虚拟机备份的主要流程](#83-oadp-实现虚拟机备份的主要流程)
    - [8.4 velero 命令使用示例](#84-velero-命令使用示例)
  - [9. 置备虚拟机实例](#9-置备虚拟机实例)
    - [9.1 虚拟机实例的引导卷来源](#91-虚拟机实例的引导卷来源)
    - [9.2 创建虚拟机：使用虚拟机实例模板（template）](#92-创建虚拟机使用虚拟机实例模板template)
    - [9.3 设置虚拟机实例类型资源 \& 偏好设置资源](#93-设置虚拟机实例类型资源--偏好设置资源)
    - [9.4 总结：DataSource 对象的来源的类型](#94-总结datasource-对象的来源的类型)
  - [10. OpenShift 虚拟化中的实时迁移](#10-openshift-虚拟化中的实时迁移)
    - [10.1 实时迁移的前提条件](#101-实时迁移的前提条件)
    - [10.2 实时迁移的预留内存计算](#102-实时迁移的预留内存计算)
    - [10.3 实时迁移的内容](#103-实时迁移的内容)
    - [10.4 实时迁移的原理](#104-实时迁移的原理)
    - [10.5 pre-copy 迁移策略的时序调用](#105-pre-copy-迁移策略的时序调用)
    - [10.6 post-copy 迁移策略的时序调用](#106-post-copy-迁移策略的时序调用)
    - [🚚 10.7 设置实施迁移的方式](#-107-设置实施迁移的方式)
    - [10.8 总结：实时迁移虚拟机的方式](#108-总结实时迁移虚拟机的方式)
  - [问题讨论](#问题讨论)
  - [参考文档](#参考文档)
  - [待解决问题](#待解决问题)

## 1. OpenShift 虚拟化相关的 Operator

| Operator | 核心功能 | 主要管理对象 / CR | 命名空间 | 关键特点 |
| ----- | ----- | ----- | ----- | ----- |
| **Network Operator** (Cluster Network Operator) | 部署和管理集群的 CNI 网络插件（如 OVN-Kubernetes），控制 Pod 网络、IPsec 加密、MTU 等核心网络配置 | 集群网络配置（Network CR） | openshift-network-operator | 控制面组件，负责 “集群默认网络” 的搭建与运维 |
| **NMState Operator** | 对集群节点进行声明式的网络状态配置，支持创建网桥、绑定（bond）、VLAN 等，并定期上报节点网络状态 | NodeNetworkConfigurationPolicy (NNCP) <br> NodeNetworkConfigurationEnactment (NNCE) <br> NodeNetworkState (NNS) | openshift-nmstate | 面向节点主机的网络配置，常用于准备 Multus 二级网络或调整物理网卡设置 |
| **MTV Operator** (Migration Toolkit for Virtualization) | 将虚拟机从源环境（如 VMware vSphere）迁移到 OpenShift 虚拟化平台 | Provider <br> NetworkMapping <br> StorageMapping <br> Plan <br> Migration | openshift-mtv | 管理迁移工作流：定义连接、映射网络/存储、制定计划并执行 |
| **OADP Operator** (OpenShift API for Data Protection) | 为工作负载（包括虚拟机）提供备份与恢复能力，基于 Velero 实现，可备份应用资源、PV 和镜像 | DataProtectionApplication (DPA) <br> BackupStorageLocation <br> VolumeSnapshotLocation <br> Backup <br> Restore <br> Schedule <br> BackupRepository <br> Hooks | openshift-adp | 面向数据保护，需配置后端对象存储；支持 KubeVirt 插件以备份 VM |

**注意**：

openshift-network-operator (管理者)：这是 **Cluster Network Operator (CNO)** 所在的命名空间。CNO 是 OpenShift 的核心控制组件，负责在集群安装和运行期间，部署和管理底层的 CNI 网络插件（如 OVN-Kubernetes）及其相关组件。

openshift-ovn-kubernetes (运行组件)：这是 OVN-Kubernetes 网络插件本身运行的地方。CNO 将 OVN-Kubernetes 所需的 ovnkube-master、ovnkube-node 等核心 Pod 部署在这个命名空间中，由它们实际负责 Pod 网络的创建、路由和策略执行。

```bash
$ oc get subscription -n <namespace>
# 查看已安装的 Operator 订阅列表

$ oc get csv -n <namespace>
# 查看 Operator 的 CSV 状态（PHASE 为 Succeeded 表示正常）
```

## 2. OpenShift 虚拟化 Operator 组件

### 2.1 Operator 安装：组件间的时序调用

```mermaid
sequenceDiagram
    autonumber
    actor U as 管理员
    participant H as OpenShift Console/OperatorHub
    participant SUB as Subscription<br/>[CR, operators.coreos.com/v1alpha1]
    participant CAT as catalog-operator<br/>[Deployment/Pod]
    participant CS as CatalogSource<br/>[CR]
    participant IP as InstallPlan<br/>[CR, v1alpha1]
    participant OLM as olm-operator<br/>[Deployment/Pod]
    participant CSV as ClusterServiceVersion<br/>[CR, v1alpha1]
    participant CRD as CRDs<br/>[CustomResourceDefinition]
    participant DEP as hco-operator<br/>[Deployment]
    participant POD as hco-operator-xxxxx<br/>[Pod]

    U->>H: 在 OperatorHub 选 OpenShift Virtualization，点 Install
    H->>SUB: 创建（指定 channel、installPlanApproval、命名空间 openshift-cnv）
    activate SUB

    SUB-->>CAT: watch 到新 Subscription
    CAT->>CS: 查询可用 operator 包（registry.redhat.io/redhat-operators）
    CS-->>CAT: 返回 bundle（含 CSV + CRD 清单）
    CAT->>IP: 创建 InstallPlan（解析出的安装步骤）
    IP-->>OLM: watch 到批准（自动或手动 Approve）
    OLM->>CSV: 创建 ClusterServiceVersion<br/>（内含全部 CRD 定义 + hco-operator Deployment 描述）
    activate CSV

    rect rgb(255, 235, 235)
        Note over OLM,CRD: 阶段一：先注册 API（顺序不可颠倒）
        loop CSV 中 spec.install.spec.clusterPermissions 等声明的所有 CRD
            OLM->>CRD: 创建 CustomResourceDefinition<br/>hyperconvergeds.hco.kubevirt.io<br/>virtualmachines.kubevirt.io 等 ~50 个
        end
    end

    rect rgb(235, 250, 235)
        Note over OLM,DEP: 阶段二：拉起 operator 本体
        OLM->>DEP: 创建 Deployment hco-operator<br/>（镜像、env、ServiceAccount 均来自 CSV spec.install）
        DEP->>POD: ReplicaSet 派生 → 启动 Pod
        activate POD
        POD->>POD: 运行 hyperconverged-cluster-operator 二进制<br/>注册 Scheme、启动 manager、watch HyperConverged
        POD-->>CSV: 更新 status（InstallSucceeded/Available）
    end

    CSV-->>OLM: Phase=Succeeded
    deactivate CSV
    SUB-->>H: 状态 Succeeded（Console 显示 Installed）
    deactivate SUB

    U->>H: （可选）创建 HyperConverged CR（或 Console 自动引导）
    H->>POD: 创建 kubevirt-hyperconverged [CR, hco.kubevirt.io/v1beta1]
    POD-->>U: 进入 operand 阶段（创建 virt-operator 等，见前面的层级图）
```

### 2.2 Operator 安装：HyperConverged 设计原理

![HCO-design](images/HCO-design.jpg)

### 2.3 Operator 安装：组件与资源间关系

```plaintext
OLM (CSV/Subscription, OpenShift Virtualization Operator 的安装记录)
  └─► hco-operator [Deployment] → hco-operator-xxxxx [Pod]
        │ watch (hco-operator Pod 监视)
        ▼
  HyperConverged kubevirt-hyperconverged [CR, ns: openshift-cnv]    ← CR 即为 "实例"
        │ reconcile (hco-operator Pod 中的 hyperconverged-cluster-operator 二进制程序同时创建以下两类资源)
        ├─ A. 下游 operator 本身（它们的 Deployment 由 HCO 部署）：
        │     virt-operator                                [Deployment → ReplicaSet → Pod]
        │     cdi-operator                                 [Deployment → Pod]
        │     cluster-network-addons-operator              [Deployment → Pod]
        │     ssp-operator                                 [Deployment → Pod]
        │     hostpath-provisioner-operator                [Deployment → Pod]
        │
        └─ B. 供这些 operator 消费的 operand CR：
              KubeVirt kubevirt-kubevirt-hyperconverged    [CR]
              CDI cdi-kubevirt-hyperconverged              [CR]
              NetworkAddonsConfig cluster                  [CR, 集群级]
              SSP ssp-kubevirt-hyperconverged              [CR]
              HostPathProvisioner hostpath-provisioner     [CR]
                    │ 各 (A) 中 operator 再 reconcile 自己的 CR
                    ▼
              virt-api           [Deployment → Pod]    ← KubeVirt CR 驱动
              virt-controller    [Deployment → Pod]
              virt-handler       [DaemonSet → 每节点一个 Pod]
              cdi-apiserver / cdi-deployment / cdi-uploadproxy    [Deployment → Pod]
              multus-cni 等      [DaemonSet → Pod]
                    │ 用户创建 VirtualMachine    [CR]
                    ▼
              virt-launcher-<vmi>-xxxxx    [Pod] → 内含 qemu-kvm 进程（真正运行的 VM）
```

**Kubernetes controller 模式的统一句式：对象声明意图，控制器收敛现实。**<br>
Operator 中可根据上游 CR 实例可通过 reconcile 创建出下游 CR，如下所示：<br>
HyperConverged CR ──hco-operator──► KubeVirt CR ──virt-operator──► (virt-api 等 Deployment)

![hco-operator-reconcile](images/hco-operator-reconcile.png)

图示：HyperConverged 实例、hco-operator Pod、reconcile 之间的关系

![openshift-virtualization-csv](images/openshift-virtualization-csv.png)

图示：通过 OpenShift Virtualization Operator 中的 CSV 资源获取此清单中可部署的 Deployment 资源

## 3. KubeVirt 顶层视角

<center><image src="images/k8s-kubevirt-arch-view.png" style="width:80%"></center>

<center>图示：Kubernetes 与 KubeVirt 的协作关系</center>

<center><image src="images/virt-associated-components.png" style="width:80%"></center>

<center>图示：KubeVirt 各组件协同关系</center>

## 4. OpenShift 虚拟化资源管理

### 4.1 虚拟机实例类型 & 虚拟机偏好设置

```bash
$ oc get vm -A -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,STATUS:.status.printableStatus
#指定格式输出虚拟机实例信息  

$ oc get vmclusterinstancetypes
#获取集群中预定义的虚拟机实例类型

$ oc get vmcp    #集群级资源
$ oc get vmp     #命名空间级资源
#获取虚拟机偏好设置（CPU/内存/主机构建设置的预设模板）

$ oc get datasources -n openshift-virtualization-os-images
#获取可用的虚拟机可引导卷（已封装的黄金镜像）
```

关于虚拟机实例类型（InstanceTypes）与虚拟机偏好设置（Preferences）的联系与区别：

KubeVirt 把 VM 规格拆成了 "一硬一软" 两个对象：

| 比较维度 | InstanceType（`vmclusterinstancetypes`） | Preference（`vmcp`/`vmp`） |
| ----- | ----- | ----- |
| 管理内容 | **资源量**：vCPU 数量、内存数量 | **形态**：拓扑、机器型号、时钟、固件等 |
| 类比 | "买几核几G的机型" | "系统盘装 Windows 还是 Linux、开不开 hyperv" |
| 冲突处理 | 与 VM spec 显式字段冲突则拒绝创建 | 只填充**未显式指定**的字段，不覆盖用户显式值 |

注意：`oc get vmcp fedora -o jsonpath='{.spec.requirements}'` 返回 CPU 与内存所需的 **最低限额**，而 `oc get vmclusterinstancetypes m1.large -o jsonpath='{.spec.}'` 返回的 CPU 与内存只要大于等于前者的最低限额，即 virt-controller 可设置并运行虚拟机。

### 4.2 Web 控制台：热插拔的 CPU 与内存

- 只能为基于模板创建的虚拟机修改 CPU 和内存。 对于使⽤实例类型创建的虚拟机，⽆法通过此操作修改。
- OpenShift 会⽴即将这些更改应⽤到 `VirtualMachine` 对象，并触发**实时迁移**，将更改应⽤到正在运⾏的虚拟机实例。
- ⽆需重新启动虚拟机即可使这些更改⽣效。内核版本为 5.16 或更⾼版本的 Linux 客⼾机以及具有最新 `viomem` 驱动程序的 Windows 客⼾机⽀持实时迁移。
- 可以热插拔最多 4 倍于初始分配值的 CPU 和内存。 例如，初始配置为 1 个 vCPU 和 2 GB 内存的虚拟机，在⽆需重启的情况下最⾼可扩展⾄ 4 个 vCPU 和 8 GB 内存。

### 4.3 Web 控制台：更改虚拟机实例类型

- 只能为基于实例类型创建的虚拟机修改实例类型。对于使⽤模板创建的虚拟机，⽆法通过此⽅式修改。
- 与 CPU 和内存的热插拔情况类似，系统会触发**实时迁移**，从⽽将更改应⽤到运⾏中的虚拟机实例。

## 5. virtctl 命令行使用

### 5.1 虚拟机信息查询

```bash
$ virtctl fslist <vm-name> -n <namespace>
#查看可供 VMI 使⽤的⽂件系统列表

$ virtctl guestosinfo <vm-name> -n <namespace>
#查看有关 VMI 操作系统的客⼾机代理信息
```

### 5.2 暴露虚拟机被外部访问

```bash
$ virtctl expose vmi rhel9-mariadb --name backend --type ClusterIP --port 80 --target-port 8080
#创建名为 rhel9-mariadb 虚拟机的 service 资源

$ virtctl expose vm hello-web --name=hello-web --type=ClusterIP --port=80 --target-port=80
#创建名为 hello-web 虚拟机的 service 资源
```

### 5.3 导出虚拟机

```bash
$ oc get vmexport
NAME            SOURCEKIND       SOURCENAME   PHASE
fedora-export   VirtualMachine   fedora-vm    Ready
#查看 VirtualMachineExport 资源

$ oc describe vmexport/fedora-export
#查看指定的 VirtualMachineExport 资源信息
```

**VirtualMachineExport** 资源定义示意：

```yaml
# file: fedora-export.yaml
apiVersion: export.kubevirt.io/v1beta1
kind: VirtualMachineExport
metadata:
  name: fedora-export
  namespace: vms
spec:
  source:
    apiGroup: "kubevirt.io"
    kind: VirtualMachine
    name: fedora-vm  #要导出的虚拟机的名称
  ttlDuration: 1h    #⾃动删除导出内容前的等待时间
```

导出虚拟机，并下载 **虚拟机清单捆绑包** 或 **虚拟机磁盘卷镜像**：

```bash
$ virtctl vmexport create --vm=fedora-vm fedora-export
VirtualMachineExport 'vms/fedora-export' created successfully
#指定虚拟机名称导出虚拟机

$ virtctl vmexport download fedora-export \
  --keep-vme \
  --manifest \
  --include-secret \
  --output fedora-vm.yml
VirtualMachineExport 'vms/fedora-export' created successfully
#--keep-vme 选项：下载完毕后，virtctl 命令会⾃动删除 VirtualMachineExport 资源。此选项可以保留 VirtualMachineExport 资源。
#--manifest 选项：可以下载清单捆绑包，⽽使⽤ --volume 选项则可下载虚拟机磁盘。
#--include-secret 选项：在清单捆绑包中包含导出令牌机密。
#--output 选项：导出虚拟机的清单⽂件名。

🔥 可直接下载导出的虚拟机磁盘，并同时创建 VirtualMachineExport 资源。
$ virtctl vmexport download fedora-export \
  --keep-vme \
  --volume fedora-vm \
  --output fedora-vm-disk.img.gz
Downloading file: 1.02 MiB [===========>] 235.20 KiB p/s
Download finished successfully
#--volume 选项：要导出的卷的名称。
#--output 选项：导出虚拟机的卷镜像的⽂件名。可以将 .img 扩展⽤于原始卷镜像，⽽将 .img.gz 扩展⽤于压缩镜像。
#
# 注意：
#   1. 为了确保数据⼀致性，必须先停⽌虚拟机，然后再导出。
#   2. 如果虚拟机正在运⾏，VirtualMachineExport 资源将保持 Pending 状态，直到虚拟机关闭为⽌。
```

![virtctl-vmexport](images/virtctl-vmexport.png)

若要从正在运⾏的虚拟机导出数据，必须先创建虚拟机快照（snapshot），然后使⽤ virtctl vmexport 命令从这个快照导出虚拟机。

```bash
$ virtctl vmexport create \
  --snapshot=fedora-snapshot \
  fedora-export-snapshot
VirtualMachineExport 'vms/fedora-export-snapshot' created successfully
$ oc get vmexport
NAME                     SOURCEKIND               SOURCENAME        PHASE
fedora-export-snapshot   VirtualMachineSnapshot   fedora-snapshot   Ready
```

导出完毕后，删除虚拟机导出：

```bash
$ virtctl vmexport delete fedora-export-snapshot
VirtualMachineExport 'vms/fedora-export-snapshot' deleted successfully
```

### 5.4 导入虚拟机

1️⃣ 从清单捆绑包导入虚拟机：

可以使⽤通过 virtctl vmexport 命令导出的清单捆绑包，从另⼀个 OpenShift 虚拟化集群导⼊虚拟机。目标集群会使⽤清单中的证书和导出令牌，从源集群下载虚拟机磁盘镜像。使⽤ oc apply 命令来导⼊通过 virtctl vmexport 命令创建的清单捆绑包：

```bash
$ oc apply -f fedora-vm.yml
configmap/export-ca-cm-fedora-export created
virtualmachine.kubevirt.io/fedora-vm created
secret/header-secret-fedora-export created
#注意：OpenShift 虚拟化会将虚拟机导⼊到与源集群相同的命名空间。必须先在⽬标集群上创建该命名空间，然后才能导⼊虚拟机。 
```

2️⃣ 导入磁盘镜像：

OpenShift 虚拟化可以导⼊使⽤ ISO、raw 或 qcow2 格式的磁盘镜像。

```bash
$ virtctl image-upload dv fedora-rootdisk \  #1
  --size 30Gi \  #2
  --storage-class ocs-external-storagecluster-ceph-rbd-virtualization  #3
  --image-path fedora-vm-disk.img.gz \  #4
PVC vms/fedora-rootdisk not found
DataVolume vms/fedora-rootdisk created
Waiting for PVC fedora-rootdisk upload pod to be ready...
Pod now ready
Uploading data to https://cdi-uploadproxy-openshift-cnv.apps.ocp4.example.com
776.56 MiB / 776.56 MiB [=======================================] 100.00% 6s
Uploading data completed successfully, waiting for processing to complete, you can hit ctrl-c without 
interrupting the progress
Processing completed successfully
Uploading fedora-vm-disk.img.gz completed successfully
#1. 要创建的数据卷的名称
#2. 数据卷的⼤⼩，必须⾜够⼤以便能够导⼊镜像
#3. 数据卷的存储类
#4. 本地计算机上要导⼊的磁盘镜像的路径

$ virtctl create vm --name fedora-import --volume-pvc src:fedora-rootdisk | oc apply -f -
virtualmachine.kubevirt.io/fedora-import created
#从导入的虚拟机磁盘，创建虚拟机。
```

![virtctl-image-upload](images/virtctl-image-upload.png)

### 5.5 管理虚拟机快照（snapshot）

1️⃣ 创建虚拟机快照：

**VirtualMachineSnapshot** 资源定义示意：

```yaml
# file: mariadb-server-20250905.yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: mariadb-server-20250905
  namespace: my-project
spec:
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: mariadb-server
```

```bash
$ oc apply -f mariadb-server-20250905.yaml
#创建 mariadb-server 虚拟机快照
```

2️⃣ 恢复虚拟机快照：

必须先停⽌虚拟机，然后才能恢复快照。要恢复快照，先定义 VirtualMachineRestore 资源。

```bash
$ oc get virtualmachinesnapshot
NAME                     SOURCEKIND     SOURCENAME     PHASE     READYTOUSE ...
db-before-schema         VirtualMachine mariadb-server Succeeded true       ...
mariadb-server-20250905  VirtualMachine mariadb-server Succeeded true       ...
#查看当前项目中的虚拟机快照列表信息
```

```yaml
# file: restore-db.yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineRestore
metadata:
  name: restore-db
spec:
  target:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: mariadb-server
  virtualMachineSnapshotName: mariadb-server-20250905    #指定虚拟机快照进行虚拟机恢复
```

```bash
$ oc apply -f restore-db.yaml
#恢复虚拟机快照
```

3️⃣ 删除虚拟机快照：

快照会占⽤后端存储上的磁盘空间，因此请删除不再使⽤的快照。

```bash
$ oc delete virtualmachinesnapshot mariadb-server-20250905
virtualmachinesnapshot.snapshot.kubevirt.io "mariadb-server-20250905" deleted
```

4️⃣ 复制 Kubernetes 卷快照：

虚拟机快照依赖于 Kubernetes 卷快照（VolumeSnapshot）。在拍摄虚拟机快照时，OpenShift 虚拟化为每个虚拟机磁盘创建⼀个 Kubernetes
卷快照。如果虚拟机有四个磁盘使⽤⽀持快照的存储类，则 OpenShift 虚拟化会创建四个 Kubernetes 卷快照，每个磁盘各⼀个。

```bash
$ oc get volumesnapshots
NAME                                       SOURCEPVC
vmsnapshot-…-volume-dbdata           ...   mariadb-server-dbdata-…
vmsnapshot-…-volume-dbredo           ...   mariadb-server-dbredo-…
vmsnapshot-…-volume-dbundo           ...   mariadb-server-dbundo-…
vmsnapshot-…-volume-mariadb-server   ...   mariadb-server
```

复制个别磁盘并将它附加到虚拟机：可以将 Kubernetes 卷快照恢复为新的 PVC。然后，可以将新 PVC 附加为虚拟机磁盘并访问其内容。复制虚拟机磁盘快照并将其附加到虚拟机，可⽤于检查磁盘的内容，或将相同的初始数据⽤于多个虚拟机。**卷快照将克隆为附加到虚拟机的 PVC。**

### 5.6 管理虚拟机克隆

1️⃣ **克隆整个虚拟机**：

克隆的虚拟机应处于关机状态，克隆正在的运行的虚拟机可能会造成数据不一致。

```bash
#生成 VirtualMachineClone 资源定义
$ virtctl create clone --source-name golden-vm \
  --target-name new-vm
apiVersion: clone.kubevirt.io/v1alpha1
kind: VirtualMachineClone
metadata:
  creationTimestamp: null
  name: clone-rglbs
spec:
  source:    #定义要克隆的源虚拟机
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: golden-vm
  target:    #定义从克隆创建的新虚拟机的名称
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: new-vm
  template: {}
status: {}
```

```bash
$ oc apply -f <virtualmachineclone_manifest>.yaml
#创建 VirtualMachineClone 资源

$ oc get virtualmachineclone
#查看 VirtualMachineClone 资源
```

2️⃣ **克隆虚拟机磁盘**：

OpenShift 虚拟化中的 `StorageProfile` 资源中使用 `cloneStrategy` 定义了虚拟机克隆相关的策略。如下所示，StorageProfile 中关联的存储类与克隆策略：

![storageprofile-clonestrategy](images/storageprofile-clonestrategy.png)

在创建或克隆整个虚拟机时，OpenShift 虚拟化会创建所需的 DataVolume 资源。也就是说，**使用 DataVolume 资源编排克隆过程**。因此，克隆单个磁盘需要创建 DataVolume 资源。在删除虚拟机时，OpenShift 虚拟化也会删除关联的 DataVolume 资源以及底层的 PVC 和 PV 资源。**OpenShift 虚拟化不会⾃动删除独⽴于虚拟机创建的 DataVolume 资源，可以将 DataVolume 资源重新⽤于其他虚拟机。**

克隆虚拟机磁盘所需的 DataVolume 资源定义如下：

```yaml
# file: documenrootDV.yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: documentroot-clone1
spec:
  storage:    #提供新的磁盘特征。磁盘⼤⼩必须等于或⼤于源 PVC ⼤⼩。
    resources:
      requests:
        storage: 1Gi
    storageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
  source:    #提供要克隆的 PVC 的详细信息。
    pvc:
      name: documentroot
      namespace: golden-vms
```

```bash
$ oc apply -f documenrootDV.yaml
datavolume.cdi.kubevirt.io/documentroot-clone1 created
#执行克隆虚拟机磁盘

$ oc get datavolume
NAME                  PHASE            PROGRESS   RESTARTS   AGE
documentroot-clone1   CloneInProgress                         10m
#注意：如果使⽤源 PVC 的虚拟机正在运⾏，那么 DataVolume 资源会停留在 CloneInProgress 阶段。

$ oc get datavolume
NAME                  PHASE       PROGRESS   RESTARTS   AGE
documentroot-clone1   Succeeded                         24m
#注意：停⽌虚拟机后，克隆过程将完成。可以将与 DataVolume 资源同名的新 PVC 附加到虚拟机， 然后访问其内容。 
```

### 5.7 运行临时测试 Pod

```bash
$ oc run testdb -it --rm \
  --image=registry.ocp4.example.com:8443/redhattraining/mariadb:10.5 \
  --command -- mysql --connect-timeout=5 -u devuser -p'developer' \
  -h mariadb.network-services.svc.cluster.local sakila

$ oc run udn-test -it --rm \
  --image=image-registry.openshift-image-registry.svc:5000/openshift/tools
```

## 6. OpenShift 虚拟化的存储

### 6.1 虚拟机磁盘的存在方式

- OpenShift 虚拟化中的虚拟机根磁盘与附加磁盘均通过数据卷（DataVolume）资源进行定义，数据卷资源引用持久卷声明（PersistentVolumeClaim，PVC）。
- 根磁盘对应的 PVC 采用 `volumeMode: Block`（块模式）。在向置备器（Provisioner）申请时，会请求后端存储提供块设备。该块设备可由 OpenShift 集群外部的 Ceph 存储集群或集群内部的 ODF 存储提供。若使用外部 Ceph 集群，申请的块设备位于 ceph-rbd 存储池中。
- 虚拟机附加磁盘既可采用块模式（Block），也可采用文件系统模式（Filesystem）。以文件系统模式的定义可参考如下：

  ```yaml
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: dbdata
  spec:
    storageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 10Gi
    volumeMode: Filesystem
    # Filesystem 模式的具体过程：
    # 1. 创建 RBD 映像（Image）：StorageClass 指定了 RBD 驱动，CSI 会在后端 Ceph 集群创建一个块设备映像。
    # 2. 格式化文件系统：在 Filesystem 模式下，CSI 驱动会在该块设备上创建文件系统。根据 Red Hat 文档，RBD 的 Filesystem 模式默认且支持的文件系统类型为 ext4。
    # 3. 挂载到节点：创建好文件系统后，该卷会以目录形式挂载到节点上，供 Pod 通过 volumeMounts 使用。
    #    若指定 volumeMode: Block，则会跳过格式化步骤，直接将裸块设备映射给容器（需使用 volumeDevices）。
  ```

- 🔥 虚拟机根磁盘和附加磁盘（卷模式提供）与后端存储的对应关系：

  ![datavolume-block-rbd-image](images/datavolume-block-rbd-image.png)

- 🔥 虚拟机附加磁盘（文件系统模式提供）与后端存储的对应关系：

  ![datavolume-filesystem-nfs-storage](images/datavolume-filesystem-nfs-storage.png)

### 6.2 OpenShift 集群中默认的 StorageClass 与 BucketClass

- 部署 OpenShift 集群时，Operator 会自动创建供对象存储使用的 openshift-storage.noobaa.io StorageClass。同时，一个默认的 BucketClass 也会被自动创建，它包含了指向默认 BackingStore 的数据放置策略。集群管理员后续创建 OBC 时，直接指定这个 StorageClass 即可。
- 在 NooBaa 相关的 StorageClass 定义中，provisioner 字段的值通常是 openshift-storage.noobaa.io/obc。这个值的作用是告诉 Kubernetes 的 OBC 控制器：“这个存储类申请的对象桶，应该由 NooBaa 的 OBC provisioner 来处理”。它是 NooBaa Operator 内置能力的一部分，随 NooBaa 核心组件一同就绪，并非一个需要额外单独部署的独立进程。

  ![noobaa-object-storage-claim-default](images/noobaa-object-storage-claim-default.png)

### 6.3 OpenShift 集群中存在的多种 provisioner

它们服务于以下不同类型的存储：

- **CSI 驱动**（用于块和文件存储）：
  - OpenShift 集群中真正对应 CSI 驱动的是 Ceph 的 RBD（块）和 CephFS（文件系统）置备器。它们的名称中会明确包含 csi 标识，如 `openshift-storage.rbd.csi.ceph.com` 和 `openshift-storage.cephfs.csi.ceph.com`，它们都作为 StorageClass 识别的 CSI 驱动标识符。Red Hat 文档也明确指出，RBD 和 CephFS 的动态置备请求是由 Red Hat Ceph Storage 的 CSI 驱动来处理的。

    > 说明：CSI 驱动本身就是那个实现了标准接口、并去调用底层存储功能的插件实体

  - openshift-storage.rbd.csi.ceph.com 标识符：实际处理置备请求的是 `csi-rbdplugin-provisioner-* pod`，而 `csi-rbdplugin-* pod`（每个节点一个）主要负责在节点上挂载卷。

    > 此类 Pod 中包含的两类容器：<br>
    > 1️⃣ CSI 驱动容器：这是真正干活的 “插件”，包含了与 Ceph 集群通信、操作 RBD/CephFS 的全部逻辑。<br>
    > 2️⃣ Sidecar 容器（如 external-provisioner）：这是辅助工具，负责监听 Kubernetes 的 PVC 变化，然后调用同 Pod 内的驱动容器。

  - openshift-storage.cephfs.csi.ceph.com 标识符：与 RBD 类似，置备逻辑主要在 `csi-cephfsplugin-provisioner-* pod` 中，而 `csi-cephfsplugin-* pod`（每个节点一个）负责节点上文件系统的挂载。

    ![odf-provisioner-rbd-cephfs](images/odf-provisioner-rbd-cephfs.png)

- **NooBaa Provisioner**（用于对象存储）：
  - `openshift-storage.noobaa.io/obc` 是专门处理 **ObjectBucketClaim (OBC)** 的置备者。它的作用是调用 NooBaa 的多云网关能力来创建 S3 桶，而不是通过 CSI 接口来挂载卷。虽然同属 ODF 提供的存储能力，但它实现对象存储置备的方式与 CSI 驱动是两条不同的技术路径。
  - openshift-storage.noobaa.io/obc 标识符：这个 provisioner 标识符对应的处理机制不是一个独立的 "驱动进程" 运行在某个 noobaa pod 里。它是 NooBaa Operator 所管理的能力的一部分。当集群管理员创建 OBC 时，是 NooBaa 的 Operator/控制器逻辑感知到这个请求，然后调用 NooBaa 核心服务（noobaa-core-* pod）来创建实际的 S3 桶和账户。它不遵循 CSI 的插件模型。

    ![odf-provisioner-noobaa](images/odf-provisioner-noobaa.png)

总结比较：

| provisioner | 功能实现 |
| ----- | ----- |
| CSI provisioner（RBD/CephFS） | 遵循标准的 CSI 规范，有独立的 provisioner pod 和 node pod 分工，通过 Unix domain socket 与 kubelet 通信。 |
| NooBaa provisioner（OBC） | 是 OpenShift 对象存储接口（OBC API）的一个实现。它不挂载卷，而是与 NooBaa 的 S3 服务交互来创建桶。其"识别"发生在 Kubernetes 的 OBC 控制器层面，并由 NooBaa Operator 协调完成，而非由某个特定 pod 内的"驱动"识别。 |

### 6.4 各类 provisioner 如何识别 openshift-storage 开头的标识符？

这些 openshift-storage 开头的标识符，并非由某个程序去 “解析” 字符串前缀来识别。它的识别机制是：Kubernetes 的控制器会将 StorageClass 中声明的 provisioner 字段值，与外部 Provisioner 进程启动时注册的名称进行精确匹配。

1️⃣ **CSI Provisioner（RBD/CephFS）的识别机制**：

对于 openshift-storage.rbd.csi.ceph.com 这类 CSI 标识符，识别过程发生在 Kubernetes 的 PVC 控制器与外部 CSI Provisioner 之间：

- 控制器打标：当 PVC 使用某个 StorageClass 时，Kubernetes 的 PV 控制器会读取该 StorageClass 的 provisioner 字段，并将其写入 PVC 的一个特定 annotation（volume.beta.kubernetes.io/storage-provisioner）。
- Provisioner 监听与匹配：csi-rbdplugin-provisioner pod 或 csi-cephfsplugin-provisioner pod 启动时，会通过 --provisioner 参数声明自己的身份（例如 openshift-storage.rbd.csi.ceph.com）。这个进程会持续监听集群中的 PVC，只有当 PVC 上的 annotation 值精确等于自己启动时声明的名称，它才会接手处理这个 PVC 的置备请求。
- 前缀的由来：openshift-storage 这个前缀之所以出现，是因为 ODF/Rook 在部署 CSI 驱动时，默认使用 Operator 所在的命名空间作为驱动名称的前缀。它只是一个静态字符串，不参与动态的逻辑判断。

2️⃣ **NooBaa Provisioner 的识别机制**：

OpenShift 集群提供两种对象存储服务：多云对象⽹关（**NooBaa MCG**）和 Ceph RADOS 对象⽹关（**Ceph RGW**）。这两种服务均通过 aws 提供程序插件与 OADP 完全兼容。

对于 openshift-storage.noobaa.io/obc 处理方式如下：

- OBC 控制器（即 Provisioner）：它不是一个独立的 Pod，而是运行在 noobaa-operator Pod 中，作为 Pod 内进程内的一段代码，以逻辑模块内嵌其中。对外交互时它表现为 provisioner 身份（noobaa.io/obc），对内由 Operator 统一管理生命周期。当创建 ObjectBucketClaim 时，OBC 控制器会查看 OBC 所引用的 StorageClass，并确认其 provisioner 字段是否为 openshift-storage.noobaa.io/obc。
- 匹配后调用：一旦该字段匹配，NooBaa 的协调逻辑就会被触发，进而调用 NooBaa 核心服务（noobaa-core Pod）去创建实际的 S3 桶和账户。

  > noobaa-operator 这个 Deployment 部署的 noobaa-operator Pod 里跑着一个进程，它同时承担两个角色：<br>
  > 1️⃣ Operator 角色：管理 MCG 核心组件（noobaa-core、endpoint、DB 等）的部署与调和<br>
  > 2️⃣ OBC 控制器角色：通过内置的 objectbucket.io provisioner 库，watch 所有 OBC 实例，执行 Provision/Delete 逻辑。

🧬 图示：集群管理员创建 OBC 时各组件的调用时序关系

```mermaid
sequenceDiagram
    autonumber

    actor User as 用户/应用
    participant K8s as Kubernetes API
    participant SC as StorageClass (openshift-storage.noobaa.io)
    participant OBC as ObjectBucketClaim (OBC)
    participant Op as NooBaa Operator
    participant OBCc as OBC 控制器 (内嵌 Provisioner<br/>objectbucket.io 库)
    participant BC as BucketClass
    participant MCG as NooBaa MCG (noobaa-core / endpoint)
    participant SecretCM as Secret & ConfigMap

    Note over User, K8s: 1. 预备阶段
    Note right of Op: Operator 部署并调和 MCG 组件<br/>OBC 控制器随 Operator 进程一同运行
    Op->>MCG: 部署/调和 noobaa-core、endpoint 等
    Op->>K8s: 确保 StorageClass 与默认 BucketClass 存在

    User->>K8s: 创建 OBC (指定 storageClassName)
    K8s->>OBC: 持久化 OBC 资源

    Note over OBC, OBCc: 2. 监听与触发阶段
    OBCc->>K8s: Watch OBC 事件 (InForm er)
    K8s-->>OBCc: 推送 OBC 创建事件
    OBCc->>OBC: 校验 storageClassName 是否匹配 noobaa.io/obc

    Note over OBCc, BC: 3. 策略解析阶段
    OBCc->>OBC: 读取 OBC 配置 (bucketName / generateBucketName)
    alt OBC 指定了 BucketClass
        OBCc->>BC: 读取放置策略 (Placement Policy)
        BC-->>OBCc: 返回 BackingStore / NamespaceStore 映射
    else OBC 未指定 BucketClass
        OBCc->>OBCc: 使用默认策略 (noobaa-default-bucket-class)
    end

    Note over OBCc, MCG: 4. 资源创建阶段
    OBCc->>MCG: 调用 noobaa-core API 创建底层 Bucket
    MCG-->>OBCc: 返回 Bucket 名称及连接信息
    OBCc->>MCG: 创建访问账户 (Access Key / Secret Key)
    MCG-->>OBCc: 返回凭证信息

    Note over OBCc, K8s: 5. 资源回写与完成阶段
    OBCc->>K8s: 创建 ObjectBucket (OB) 资源 (集群级)
    OBCc->>K8s: 在 OBC 命名空间生成 Secret 和 ConfigMap
    K8s->>SecretCM: 持久化凭证与连接信息
    OBCc->>K8s: 更新 OBC 状态为 Bound (绑定至 OB)

    Note over User, SecretCM: 6. 应用使用阶段
    User->>SecretCM: 挂载/读取 Secret 和 ConfigMap
    User->>MCG: 通过 S3 API 读写数据 (经 noobaa-endpoint)
```

**总结**：

在底层实际上是 Kubernetes 基于 **annotation 的过滤机制** 与 **Provisioner 进程基于自身注册名称的精确匹配** 相结合的结果。openshift-storage 只是 ODF 默认采用的一个命名前缀，用于避免与其他集群或组件的 provisioner 名称冲突。

### 6.5 更改虚拟机磁盘的存储类（StorageClass）

借助存储类迁移，可以将正在运⾏的虚拟机上的⼀个或多个磁盘实时迁移到其他存储类。存储类迁移⼀次只能迁移⼀个虚拟机，并且该虚拟机必须处于 **运⾏状态**。在存储类迁移期间，虚拟机上正在运⾏的进程不会中断，迁移磁盘上的数据仍然可⽤。

**迁移的本质：数据复制到新后端**。当为虚拟机磁盘更改存储类时，系统会基于目标存储类创建一个新的 PVC/DataVolume，然后将原磁盘的数据复制过去。数据复制完成后，虚拟机的磁盘引用会指向新的卷，原卷随后可被清理。总之，在 OpenShift Virtualization 里，它通过 “新建目标卷 + 复制数据 + 切换引用” 来实现。

**在线迁移（虚拟机运行中）**：如果虚拟机正在运行且满足实时迁移条件，OpenShift Virtualization 会利用 KubeVirt 的卷迁移机制。它会在后台将数据复制到新存储类对应的卷，同时虚拟机保持运行，最终通过一次实时迁移完成切换。这个过程对业务影响很小。

需要注意的点：并非所有存储类组合都支持：迁移能否成功取决于源和目标 CSI 驱动的能力。

💥 功能状态：在部分 OpenShift 版本中，原生存储类迁移可能仍标记为技术预览（Technology Preview），生产环境使用前需确认版本支持情况。

### 🧪 6.6 示例：HostPath Provisioner 支持的 hostpath 存储类型

HyperConverged Operator（HCO）原生支持 HostPathProvisioner Operator（HPP），因此，可创建 **HostPathProvisioner CR 实例**，并务必 **手动定义** StorageClass 以及 DataVolume（自动创建对应的 PVC），即可运行虚拟机实例，整体过程如下所示：

1️⃣ 定义 HostPathProvisioner CR 实例：

```yaml
# file: hostpath-provisioner.yaml
apiVersion: hostpathprovisioner.kubevirt.io/v1beta1
kind: HostPathProvisioner
metadata:
  name: hostpath-provisioner
spec:
  imagePullPolicy: IfNotPresent
  pathConfig:
    path: /var/hpvolumes    #每个节点上用于分配卷的目录
    useNamingPrefix: false
```

```bash
$ oc create -f hostpath-provisioner.yaml
```

2️⃣ 查看集群中支持的 CSI 驱动类型：

```bash
$ oc get csidrivers
```

![csidrivers](images/csidrivers.png)

3️⃣ 手动定义 StorageClass 对象：

```yaml
# file: hostpath-provisioner-sc.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: hostpath-provisioner
provisioner: kubevirt.io.hostpath-provisioner    #上述对应的 CSI 驱动
reclaimPolicy: Delete
volumeBindingMode: Immediate
```

```yanl
$ oc create -f hostpath-provisioner-sc.yaml
```

查看创建的 HostPathProvisioner CR 实例，StorageClass 与 StorageProfile 对象：

![hostpathprovisioner-storageclass-profile](images/hostpathprovisioner-storageclass-profile.png)

4️⃣ 手动定义 DataVolume 对象：

**方式1**：

```yaml
# file: rhel9-mariadb-dv.yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataVolume
metadata:
  name: rhel9-mariadb-dv
  namespace: vm-test
spec:
  source:
    upload: {}                # ★ 声明数据来源为 "待上传"
  storage:                    #用 storage 而非 pvc：CDI 按 StorageProfile 补全 volumeMode 等
    storageClassName: hostpath-provisioner
    accessModes: ["ReadWriteOnce"]
    resources:
      requests:
        storage: 10Gi         #是控制的 "对应容量"
```

```bash
$ oc apply -f rhel9-mariadb-dv.yaml
#CDI 自动创建同名 PVC
```

DataVolume 与 PVC 对象创建后，PVC 直到虚拟机镜像上传至 DataVolume 之前将处于 *Pending* 状态：

![datavolume-pvc-status-1](images/datavolume-pvc-status-1.png)

```bash
$ qemu-img convert -O raw rhel9-mariadb.qcow2 rhel9-mariadb.raw
$ oc project vm-test    #切换项目：在项目内创建数据卷
$ virtctl image-upload dv rhel9-mariadb-dv --image-path=./rhel9-mariadb.raw --size=10Gi --insecure
#QCOW2 格式镜像可转换为 RAW 格式后上传
```

待虚拟机镜像上传完成后，DataVolume 状态返回 Succeeded，并且 PVC 状态返回 Bound。**PVC 的 CAPACITY 被分配 99Gi，这种行为是 HostPath Provisioner（HPP）legacy 池把卷容量上报为节点池文件系统尺寸的 provisioner 行为。**

![datavolume-pvc-status-2](images/datavolume-pvc-status-2.png)

**方式2**：*推荐方式*

```bash
$ oc project vm-test    #切换项目：在项目内创建数据卷
$ virtctl image-upload dv vm-migrate --size 10Gi --storage-class hostpath-provisioner --image-path rhel9-mariadb.qcow2
```

5️⃣ 查询 DataVolume 与 PVC，并创建虚拟机实例：*来自方式2的 DataVolume*

```bash
$ virtctl create vm --name vm-migrate-os --volume-pvc src:vm-migrate | oc apply -f -
```

![virtctl-dv-vm-1](images/virtctl-dv-vm-1.png)

![virtctl-dv-vm-2](images/virtctl-dv-vm-2.png)

> 💥 注意：通过这种方式创建运行的虚拟机实例，PVC 采用 Filesystem 的卷模式，无法进行实时迁移！

## 7. MTV 实现虚拟机迁移至 OpenShift 虚拟化

<center><img src="images/mtv-high-level-workflow.png" style="width:80%"></center>

<center>图示：MTV 的高层次工作流（各资源间的协同）</center>

<center><img src="images/mtv-detailed-workflow.png" style="width:80%"></center>

<center>图示：OpenShift 虚拟化迁移流程细节</center>

## 8. OADP 备份 KubeVirt 虚拟机

<center><img src="images/OADP-arch.png" style="width:80%"></center>

<center>图示：基于 Velero 的 OADP（OpenShift API for Data Protection）备份框架</center>

<center><img src="images/OADP-backup-progress.png" style="width:80%"></center>

<center>图示：OADP 备份 OpenShift 应⽤的流程</center>

### 8.1 OADP 备份机制矩阵

针对虚拟机中备份不同类型卷的方式：

| 备份方式 | Block 卷（块设备） | Filesystem 卷（文件系统） | 核心功能与机制说明 |
| ----- | ----- | ----- | ----- |
| FSB - Restic | ❌ 不支持 | ✅ 支持 | 传统文件级备份。依赖节点代理（Node Agent）挂载卷后读取文件，不支持 Block 模式。 |
| FSB - Kopia | ❌ 不支持 | ✅ 支持 | 新一代文件级备份（FSB）。直接读取挂载后的文件系统，支持去重和加密。不支持未格式化的 Block 卷。 |
| CSI（仅快照） | ✅ 支持 | ✅ 支持 | 仅调用 CSI 接口创建底层存储快照。快照数据保留在存储后端，不搬运到对象存储。 |
| CSI Data Mover | ✅ 支持 | ✅ 支持 | 创建 CSI 快照后，将快照数据搬运到对象存储（S3）。其底层强制调用 Kopia 作为数据搬运/上传引擎，无论 DPA 配置如何。 |
| CSI Data Mover（内置 Kopia） | ✅ 支持 | ✅ 支持 | 这是 Data Mover 的内部实现逻辑。Kopia 在这里的作用是处理块数据流并进行加密、去重，最终写入 S3 桶的 kopia 目录。它在这里不是 FSB。 |

**FSB 是一种备份 “方式”，而 Kopia 和 Restic 是执行这种备份的 “工具”。** 在 OADP 中，FSB 是目标，Kopia/Restic 是实现该目标的具体引擎。

- FSB（文件系统备份）：这是一个流程/功能概念。它指 OADP 通过读取已挂载的卷文件系统，将文件备份到对象存储的过程，也称为 Pod 卷备份 (PVB)。它通常用于云厂商不支持快照或使用 NFS 的场景。
- Restic：一个开源备份工具。它是 OADP 早期版本实现 FSB 的唯一选择（1.2 及更早版本），在 1.3 版本之前是默认安装的引擎。
- Kopia：另一个更新、更快的开源备份工具。从 OADP 1.3 开始，它被引入作为 FSB 的可选上传器（Uploader），并且在 Data Mover 场景下是强制使用的引擎。

**CSI Data Mover 中 Kopia 的角色是什么？**

当虚拟机根磁盘（Block 卷）需要备份到 S3 时，OADP 走的是 CSI Data Mover 路径：

- 调用 CSI 创建卷快照（Snapshot）。
- 启动一个临时的 Data Mover Pod，将这个快照作为块设备挂载。
- Kopia 引擎介入：此时 Kopia 并不是在 “读取文件”，而是将整个块设备的数据流作为输入，进行分块（Chunking）、去重和加密，然后上传到 backupLocations 指定的 S3 桶中。
- 这就是为什么在桶里看到了 kopia 目录 —— 这是 Data Mover 的搬运结果。它使用了 Kopia 的底层引擎，但它执行的是块级别的数据搬运，而不是文件系统级别的 FSB。

**Filesystem 卷会怎么走？**

对于 Filesystem 模式的卷：

- 如果没有配置 Data Mover，或者 Backup 资源中没有要求搬运数据，它会走 FSB (Kopia)，直接备份目录里的文件。
- 如果配置了 Data Mover（且环境支持），它也可以走 CSI 快照，然后由 Kopia 引擎搬运。此时两种方式（直接读文件 vs 搬运快照数据）都有可能，取决于具体的 Backup CR 参数（如 snapshotMoveData: true）。

### 8.2 OADP 备份核心概念解析

| 资源名称 | 含义解析 | 类比对象 |
| ----- | ----- | ----- |
| **`StorageClass`** | 它是集群管理员定义的 “存储类别”，描述了某种存储的供给方式。当用户创建 PVC 时，通过指定 StorageClass，系统才知道用哪种后端（如 ODF 的 Ceph RBD/CephFS）和参数来动态创建 PV。它只负责 “卷” 的创建，不直接参与快照的创建过程。 | —— |
| **`Provision`**（置备器） | 严格来说，Provision 不是一个独立的 Kubernetes 资源对象，而是一个动作/过程。它指的是当 PVC 被创建时，CSI 驱动根据 StorageClass 的定义，在存储后端自动创建实际卷并生成对应 PV 的过程。在 ODF 中，这意味着 Ceph 集群里实际创建了一个块设备或文件系统。 | —— |
| **`VolumeSnapshot`** | 这是用户/开发者发起的快照请求，类似于 PVC。它是命名空间级资源，通过它告诉集群：“我想给某个 PVC 拍个快照”。它本身不存储数据，只是一个 “订单”。 | PVC（命名空间级资源） |
| **`VolumeSnapshotContent`** | 集群级资源，类似于 PV。它代表存储后端上真实存在的快照数据。它记录了快照的 CSI 驱动、后端快照句柄（Handle）以及它绑定到了哪个 VolumeSnapshot。它由集群管理员（预置备）或快照控制器（动态制备）创建。 | PV（集群级资源） |
| **`VolumeSnapshotClass`** | 它是快照的 “类别” 定义，类似于 StorageClass 之于卷。它告诉 CSI 驱动（如 ODF 的 openshift-storage.rbd.csi.ceph.com）在创建快照时使用什么参数（例如是否使用特定池）以及删除策略（DeletionPolicy）：是 Delete（删快照时连底层数据一起删）还是 Retain（保留底层数据）。 | StorageClass（集群级资源） |

### 8.3 OADP 实现虚拟机备份的主要流程

- 安装 OADP Operator，等待就绪。
- 定义 ObjectBucketClaim (OBC) 资源创建后端使用的 Bucket 资源作为备份存储位置。
- openshift-adp 项目中创建 Secret，在此 Secret 中设置访问 Bucket 的 Access Key 与 Secret Key（OBC 资源中可见）。
- openshift-adp 项目中创建 DataProtectionApplication (DPA) 资源，其中定义备份存储位置、访问用 Secret与 Bucket 等。

  ```plaintext
  ODF/NooBaa
   └── 提供 OBC API
         └── 创建 OBC（通常在 openshift-adp 命名空间）
               ├── 自动生成 Secret（AWS_ACCESS_KEY_ID / SECRET）
               └── 自动生成 ConfigMap（BUCKET_NAME / BUCKET_HOST / PORT）
                     ↓ 被引用
  OADP
   └── DataProtectionApplication (DPA)
         └── backupLocations 引用上述 Secret + bucket 名称 + S3 URL
  ```

- 为需要备份的虚拟机与其他资源添加标签（Label）。
- openshift-adp 项目中定义 Backup 资源，利用标签完成资源备份。

### 8.4 velero 命令使用示例

```bash

```

## 9. 置备虚拟机实例

### 9.1 虚拟机实例的引导卷来源

<center><img src="images/bootable-volume-object.png" style="width:80%"></center>

1️⃣ 存储⻩⾦镜像（golden image）容器磁盘（containerdisk）的容器镜像仓库。<br>
2️⃣ DataImportCron 资源按计划运⾏，以检查存储库中的镜像是否已更新，如果已更新，则将新镜像导⼊集群。<br>
3️⃣ DataSource 对象是⻩⾦镜像的引⽤。**DataSource 对象⽤于创建可引导卷，它显⽰在 Web 控制台的 Bootable Volumes 列表中。**<br>
4️⃣ ⼀个 DataVolume 对象，⽤于定义将可引导卷克隆到新虚拟机磁盘（PVC）的请求。<br>
5️⃣ DataVolume 对象⽤于指定将容器磁盘从镜像仓库克隆到 PVC。<br>
6️⃣ 从 DataVolume 对象创建的虚拟机磁盘（PVC）。

**DataImportCron** 资源触发导入容器磁盘的过程经历以下阶段：*以 centos-stream10 为例*

```plaintext
DataImportCron 触发导入
  → 创建临时 PVC：centos-stream10-<hash>
  → importer pod 把 containerdisk 内容写入该 PVC
  → CDI 对该 PVC 打 CSI 卷快照：centos-stream10-7b8634f66cec
  → ★ 删除临时 PVC（垃圾回收）
  → DataSource.spec.source 指向快照（Ready）
```

在 openshift-virtualization-os-images 项目中不存在 PVC，因为导入用的 PVC 是 "临时工"，打完快照就被销毁。

VolumeSnapshotContents 对象指向的 **snapshotHandle** 引用的存储侧的快照，此快照的克隆作为 **虚拟机的引导卷**，此快照并以单独 RBD 映像（csi-snap-<uuid>）存储于 ceph-rdb 存储池，可从以下调用链确定此过程：

![golden-image-datasource-volumesnapshotcontent-1](images/golden-image-datasource-volumesnapshotcontent-1.png)

🧬 以上过程通过如下示例演示：使用 custom-bootable-volume.yaml 文件定义 DataImportCron 资源，运行 *oc apply -f custom-bootable-volume.yaml* 后随机创建 DataSource 与临时 PVC，此资源在 openshift-virtualization-os-images 项目中持续 Pending 状态存在，通过 CSI 在 Ceph 存储侧生成 PVC 的对应快照后即刻删除。

```yaml
# file: custom-bootable-volume.yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: DataImportCron
metadata:
  annotations:
    cdi.kubevirt.io/storage.bind.immediate.requested: "true"
    cdi.kubevirt.io/storage.import.storageClass: ocs-external-storagecluster-ceph-rbd-virtualization
  labels:
    instancetype.kubevirt.io/default-instancetype: u1.medium    #虚拟机实例类型
    instancetype.kubevirt.io/default-preference: rhel.9         #虚拟机偏好设置
  name: custom-from-registry-import-cron
  namespace: openshift-virtualization-os-images
spec:
  garbageCollect: Outdated
  importsToKeep: 3
  managedDataSource: custom-from-registry
  schedule: 0 0 * * 2    #计划任务：同步远程容器镜像仓库中容器磁盘的频率
  template:
    metadata: {}
    spec:
      source:
        registry:
          url: docker://registry.ocp4.example.com:8443/redhattraining/custom-boot-source:latest    #容器磁盘地址
          secretRef: developer-registry-secret    #openshift-virtualization-os-images 与 openshift-cnv 项目中用于登录 registry 的 secret
      storage:
        resources:
          requests:
            storage: 10Gi
        storageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
```

DataImportCron 资源创建后，Ceph 存储侧快照的 RBD 映像：

![golden-image-datasource-volumesnapshotcontent-2](images/golden-image-datasource-volumesnapshotcontent-2.png)

### 9.2 创建虚拟机：使用虚拟机实例模板（template）

以下是名为 rhel9-mariadb 的虚拟机定义模板：

```yaml
# file: rhel9-mariadb-template.yaml
apiVersion: template.openshift.io/v1
kind: Template
metadata:
  annotations:
    defaults.template.kubevirt.io/disk: rootdisk
    description: Template for Red Hat Enterprise Linux 9 VM or newer. A PVC with the
      RHEL disk image must be available.
    iconClass: icon-rhel
    name.os.template.kubevirt.io/rhel9.0: Red Hat Enterprise Linux 9.0 or higher
    name.os.template.kubevirt.io/rhel9.1: Red Hat Enterprise Linux 9.0 or higher
    name.os.template.kubevirt.io/rhel9.2: Red Hat Enterprise Linux 9.0 or higher
    name.os.template.kubevirt.io/rhel9.3: Red Hat Enterprise Linux 9.0 or higher
    name.os.template.kubevirt.io/rhel9.4: Red Hat Enterprise Linux 9.0 or higher
    name.os.template.kubevirt.io/rhel9.5: Red Hat Enterprise Linux 9.0 or higher
    openshift.io/display-name: Red Hat Enterprise Linux 9 VM MariaDB
    openshift.io/documentation-url: https://github.com/kubevirt/common-templates
    openshift.io/provider-display-name: ""
    openshift.io/support-url: https://github.com/kubevirt/common-templates/issues
    openshift.kubevirt.io/pronounceable-suffix-for-name-expression: "true"
    operator-sdk/primary-resource: openshift-cnv/ssp-kubevirt-hyperconverged
    operator-sdk/primary-resource-type: SSP.ssp.kubevirt.io
    tags: hidden,kubevirt,virtualmachine,linux,rhel
    template.kubevirt.io/containerdisks: |
      registry.redhat.io/rhel9/rhel-guest-image
    template.kubevirt.io/editable: |
      /objects[0].spec.template.spec.domain.cpu.sockets
      /objects[0].spec.template.spec.domain.cpu.cores
      /objects[0].spec.template.spec.domain.cpu.threads
      /objects[0].spec.template.spec.domain.memory.guest
      /objects[0].spec.template.spec.domain.devices.disks
      /objects[0].spec.template.spec.volumes
      /objects[0].spec.template.spec.networks
    template.kubevirt.io/images: |
      https://access.redhat.com/downloads/content/479/ver=/rhel---9/9.0/x86_64/product-software
    template.kubevirt.io/provider: ""
    template.kubevirt.io/provider-support-level: Full
    template.kubevirt.io/provider-url: https://www.redhat.com
    template.kubevirt.io/version: v1alpha1
    template.openshift.io/bindable: "false"
  creationTimestamp: "2026-12-04T11:51:51Z"
  labels:
    app.kubernetes.io/component: templating
    app.kubernetes.io/managed-by: ssp-operator
    app.kubernetes.io/name: custom-templates
    app.kubernetes.io/part-of: hyperconverged-cluster
    app.kubernetes.io/version: 4.18.11
    flavor.template.kubevirt.io/small: "true"
    os.template.kubevirt.io/rhel9.0: "true"
    os.template.kubevirt.io/rhel9.1: "true"
    os.template.kubevirt.io/rhel9.2: "true"
    os.template.kubevirt.io/rhel9.3: "true"
    os.template.kubevirt.io/rhel9.4: "true"
    os.template.kubevirt.io/rhel9.5: "true"
    template.kubevirt.io/architecture: amd64
    template.kubevirt.io/type: vm
    template.kubevirt.io/version: v0.32.2
    vm.kubevirt.io/template: rhel9-server-small
    vm.kubevirt.io/template.namespace: openshift
    workload.template.kubevirt.io/server: "true"
  name: rhel9-mariadb
  namespace: replicating-create
  resourceVersion: "32372266"
  uid: 5f3fdffb-0a7d-4042-8448-b9f5fdc431df
objects:
- apiVersion: kubevirt.io/v1
  kind: VirtualMachine
  metadata:
    annotations:
      vm.kubevirt.io/validations: |
        [
          {
            "name": "minimal-required-memory",
            "path": "jsonpath::.spec.domain.memory.guest",
            "rule": "integer",
            "message": "This VM requires more memory.",
            "min": 1610612736
          }
        ]
    labels:
      app: ${NAME}
      kubevirt.io/dynamic-credentials-support: "true"
      vm.kubevirt.io/template: rhel9-mariadb
      vm.kubevirt.io/template.namespace: replicating-create
      vm.kubevirt.io/template.revision: "1"
    name: ${NAME}
    namespace: replicating-create
  spec:
    dataVolumeTemplates:
    - metadata:
        name: dv-${NAME}-rootdisk-lgp90q
      spec:
        source:
          http:
            url: http://utility.lab.example.com:8080/openshift4/images/rhel9-mariadb.qcow2    #指定虚拟机的根磁盘
        storage:
          accessModes:
          - ReadWriteMany
          resources:
            requests:
              storage: 30Gi
          storageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
          volumeMode: Block
    runStrategy: Halted
    template:
      metadata:
        annotations:
          vm.kubevirt.io/flavor: small
          vm.kubevirt.io/os: rhel9
          vm.kubevirt.io/workload: server
        labels:
          kubevirt.io/domain: ${NAME}
          kubevirt.io/size: small
      spec:
        architecture: amd64
        domain:
          cpu:
            cores: 1
            sockets: 1
            threads: 1
          devices:
            disks:
            - bootOrder: 2
              disk:
                bus: virtio
              name: cloudinitdisk
            - bootOrder: 1
              disk:
                bus: virtio
              name: rootdisk
            interfaces:
            - masquerade: {}
              model: virtio
              name: default
            rng: {}
          features:
            smm:
              enabled: true
          firmware:
            bootloader:
              efi: {}
          memory:
            guest: 2Gi
        evictionStrategy: LiveMigrate
        networks:
        - name: default
          pod: {}
        terminationGracePeriodSeconds: 180
        volumes:
        - dataVolume:
            name: dv-${NAME}-rootdisk-lgp90q
          name: rootdisk
        - cloudInitNoCloud:
            userData: |
              #cloud-config
              user: developer
              password: developer
              chpasswd:
                expire: false
          name: cloudinitdisk
parameters:
- description: VM name
  from: rhel9-[a-z0-9]{16}
  generate: expression
  name: NAME
- description: Name of the DataSource to clone
  name: DATA_SOURCE_NAME
  value: rhel9
- description: Namespace of the DataSource
  name: DATA_SOURCE_NAMESPACE
  value: openshift-virtualization-os-images
- description: Randomized password for the cloud-init user cloud-user
  from: '[a-z0-9]{4}-[a-z0-9]{4}-[a-z0-9]{4}'
  generate: expression
  name: CLOUD_USER_PASSWORD
```

使用以上虚拟机模板创建虚拟机实例：

```bash
$ oc process -f rhel9-mariadb-template.yaml \
  -p NAME=cli-vm \
  -p CLOUD_USER_PASSWORD=redhat123 | oc create -f -
virtualmachine.kubevirt.io/cli-vm created
```

### 9.3 设置虚拟机实例类型资源 & 偏好设置资源

1️⃣ VirtualMachineInstancetype 定义与创建：

```bash
$  virtctl create instancetype \
  --name replicating-create --cpu 1 --memory 3Gi \
  --namespace replicating-create
apiVersion: instancetype.kubevirt.io/v1beta1
kind: VirtualMachineInstancetype
metadata:
  creationTimestamp: null
  name: replicating-create
  namespace: replicating-create
spec:
  cpu:
    guest: 1
  memory:
    guest: 3Gi
# 直接创建虚拟机实例类型将直接返回定义

$ virtctl create instancetype \
  --name replicating-create --cpu 1 --memory 3Gi \
  -n replicating-create | oc apply -f -
virtualmachineinstancetype.instancetype.kubevirt.io/replicating-create created
# 搭配 oc apply 命令可创建虚拟机实例类型
```

2️⃣ VirtualMachinePreference 定义与创建：

```bash
$ virtctl create preference --name replicating-create \
  -n replicating-create \
  --volume-storage-class ocs-external-storagecluster-ceph-rbd-virtualization
apiVersion: instancetype.kubevirt.io/v1beta1
kind: VirtualMachinePreference
metadata:
  creationTimestamp: null
  name: replicating-create
  namespace: replicating-create
spec:
  volumes:
    preferredStorageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
# 返回输出1
```

并⾮所有 **spec 选项** 都可以通过 virtctl 命令进⾏设置。使⽤以下命令显⽰⽰例的 **vmcp.spec 部分**：

```bash
$ oc get vmcp rhel.9 -o yaml | yq -r .spec
...output omitted...
requirements:
  cpu:
    guest: 1
  memory:
    guest: 1536Mi
# 返回输出2
```

将以上 *输出1* 与 *输出2* 合并至同一文件中后编辑，如下所示：

```yaml
# file: custom-preference.yaml
apiVersion: instancetype.kubevirt.io/v1beta1
kind: VirtualMachinePreference
metadata:
  creationTimestamp: null
  name: replicating-create
  namespace: replicating-create
spec:
  volumes:
    preferredStorageClassName: ocs-external-storagecluster-ceph-rbd-virtualization
  requirements:
    cpu:
      guest: 1
    memory:
      guest: 3Gi
```

创建 VirtualMachinePreference 资源：

```bash
$ oc apply -f custom-preference.yaml
```

### 9.4 <font color="orange">总结：DataSource 对象的来源的类型</font>

- 1️⃣ 命令行 oc apply -f 命令指定资源定义文件创建 DataImportCron 资源时一并生成 DataSource 对象。
- 2️⃣ Web UI 界面中采用 **Virtualization > Bootable volumes > Add volume (with form) > Upload PVC image + Preference + Default Instance Type** 添加可引导卷，将生成 DataSource 对象。

## 10. OpenShift 虚拟化中的实时迁移

### 10.1 实时迁移的前提条件

要执⾏实时迁移，集群必须具有⾜够的 RAM 和⽹络带宽，并且虚拟机必须满⾜以下条件：

- 底层 PVC 必须使⽤ **ReadWriteMany（RWX）** 访问模式。如果不在虚拟机的 DataVolume 对象中配置访问模式（accessModes）和卷模式（volumeMode）参数，则存储配置集（storageprofile）中为存储类定义的值将应⽤到 PVC。
- pod ⽹络不得配置 bridge 绑定类型。
- 端⼝ 49152 和 49153 在虚拟机的 virt-launcher pod 中必须可⽤；如果在 masquerade ⽹络接⼝中指定了这些端⼝，则实时迁移会失败。
- 如果虚拟机定义了 CPU 模型，则集群必须具有⽀持该 CPU 的可⽤节点。

### 10.2 实时迁移的预留内存计算

OpenShift 虚拟化的虚拟机实时迁移过程中，集群必须具有⾜够的备⽤内存，以⽀持导致实时迁移的节点排空。节点被排空（drain）时（集群升级、维护），上面的 VM 必须热迁移到别的节点。VM 落位靠的是 K8s 调度器的 memory request 记账，而 KubeVirt 默认不做 **内存超配**（guest 内存 = pod 内存请求，1:1 预留）。所以集群必须预先留出足够的 "空闲内存请求容量"，否则迁移出的 VM 会卡在 Pending —— 节点已排空，VM 却无法落地。

考虑最坏的情形：正在被排空的 N 个节点，恰好个个都是 "内存最满" 的节点，它们的 VM 要同时迁入剩余节点。所以按 "N × 最重节点的内存量" 做容量冗余，而不是 N × 平均值（这是近似保守估算）。可使⽤以下公式来确定⼤约所需的备⽤内存：

```plaintext
required reserved memory = (maximum number of nodes that can drain in parallel) x (highest total VM memory request allocations across nodes)，即，

所需预留内存 ≈ (可同时排干的节点数) × (单节点最大 VM 内存请求总量)

比如，3 个节点可并行排干 × 最重节点上 VM 请求共 100Gi，那么集群至少要有大约 300Gi 的未分配内存请求容量。
```

### 10.3 实时迁移的内容

**迁移时不动的部分**：共享存储

```plaintext
源节点 virt-launcher   ──┐
                        ├── 同一块 RBD 卷（外部 Ceph，两端同时挂载）
目标节点 virt-launcher ──┘
```

源/目标的 virt-launcher pod 都通过 CSI 把 **同一个 RBD image** 挂到本地（block 模式，accessMode RWX，Ceph 天然支持多客户端并发）；磁盘数据 0 字节迁移 —— 拷贝磁盘只在 **block migration**（非共享存储迁移）时才发生，共享存储模式下根本不需要。

**迁移时的实际内容**：

| 内容 | 说明 |
| ----- | ----- |
| 内存 | QEMU 迭代式拷贝脏页（**pre-copy 循环，直到脏页速率收敛**），最后瞬间暂停源 VM、同步剩余 dirty pages + CPU/设备状态 |
| 设备状态 | CPU 寄存器、virtio 设备（含已排队未完成的 I/O 请求） |
| 存储 I/O 交接 | 切换瞬间源 QEMU 停写，目标 QEMU 从 RBD 同一位置继续读写（无数据搬迁） |
| 网络重建 | VMI 的逻辑端口绑定从源 chassis 改挂到目标 chassis（OVN port_binding 迁移）＋ 目标侧 tap/veth 按原 MAC/IP 接入 → 发 GARP 刷新交换机表项 —— 所以准确说是 "**端口身份迁移**"，而非连接状态迁移（TCP 连接本身会断，靠 guest 应用重连或 keepalive 恢复） |

正如下所示，在虚拟机完成实时迁移后，在源 master02 节点上的逻辑端口会改挂到其他目标节点（chassis）上：

![vm-ovn-port-binding](images/vm-ovn-port-binding.png)

### 10.4 实时迁移的原理

实时迁移的内存行为本质是 QEMU 的 **pre-copy（预拷贝）算法** —— 两端内存呈 **"源全量在用、目标逐轮逼近、最后瞬间交接"** 的形态；pre-copy 的设计思路是 **"跟踪变脏 + 反复重传 + 最后停写兜底"**。guest 在迁移期间必然继续改内存，机制分三层消化：

**跟踪层**：写操作必然留痕

KVM 开启迁移后为内存建立 **脏页位图**（dirty bitmap）：guest 每次写 RAM，硬件/KVM 自动把对应页的 bit 置 1 —— 硬件级记录，guest 无感知、无法绕过；拷贝某页时会清它的 bit，之后这页若再被写，bit 又会被置 1。所以 "拷贝过的页被再次修改" 完全在掌握之中，不存在遗漏。

**重传层**：每轮只补增量，直到追平

```plaintext
第1轮：拷全量，清位图
第2轮：只拷 "第1轮拷完后又被弄脏的页"，清位图
第3轮：同上,循环往复
直到：一轮内新增脏页少到能在停机预算内传完
```

某页被改了 N 次，就重传 N 次，不追求 "一次拷对"，只追求最终 "收敛"；拷贝和 guest 运行并发进行，极端情况下某页可能在传输途中又被改写，没关系：位图已记录，下一轮再发，最终状态由后面轮次纠正。

**兜底层**：切换瞬间的停写

```plaintext
源 VM 暂停（stop）
  → 此时位图冻结，不可能再有新脏页 ★ 唯一的 "保证" 发生在这里
  → 把剩余全部脏页 + CPU/设备状态一次性传完
  → 目标接管，源退出
```

只有源 VM 被暂停的这一刻，"不再变脏" 才成立；之后目标以与源完全一致的状态继续运行。

| 阶段 | 源 VM 内存 | 目标 VM 内存 |
| ----- | ----- | ----- |
| 开始 | 全量在用，正常读写 | QEMU 分配等量 RAM（内存请求已预留），内容为空 |
| 迭代拷贝 | 持续运行、持续变脏（脏页被位图 **bitmap** 跟踪） | **逐轮接收**拷贝页，每轮只补差量（被弄脏的页），内容逐渐逼近源 |
| 收敛判断 | 脏页产生速率 < 拷贝速率（或逼近停机阈值） | 已接近全量 |
| 切换（stop-and-copy） | **暂停**，最后一批脏页 + CPU/设备状态一次性拷完 | 接管，从完全一致的状态继续运行 |
| 结束后 | virt-launcher pod 删除，内存释放 | 正式接管，成为唯一运行副本 |

- **脏页跟踪**：源 QEMU 用内存位图记录每轮拷贝后被 guest 改写的页，下一轮只重传这些页 —— 所以带宽消耗是 "全量一遍 + 每轮增量"，不是反复全量。
- **收敛条件**：当一轮中新增脏页少到能在停机预算内传完（OpenShift 受 completionTimeoutPerGiB、停机时间上限约束），就进入切换；**<font color="orange">若迟迟不收敛，可选策略介入</font>**：
  - `post-copy`（allowPostCopy）：反向思路 —— 目标先 "空壳" 启动运行，缺页时按需从源拉取（page fault 触发按需传输），源保持运行直到传完再退出。
  - `auto-converge`（allowAutoConverge）：主动降源 VM 的 CPU 配额，压低脏页产生速率，强制收敛。
- **内存请求的双重占用**：迁移期间源、目标节点都按 VM 的内存 request 记账（目标 pod 调度时就已预留），所以 **<font color="red">迁移窗口内集群要承担 2×内存请求</font>** —— 这也正是前面 "预留内存容量" 公式关注的点。
- 目标节点上未被拷贝触及的页不占用实际物理内存（按需落地），所以拷贝期间目标的实际物理占用通常小于全量，但调度/request 层面按全量预留。

### 10.5 pre-copy 迁移策略的时序调用

OpenShift 虚拟化实时迁移的完整时序如下（参与方标注资源类型，按 "准备 → 预拷贝 → 切换 → 收尾" 四段组织）：

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户/系统
    participant MIG as VirtualMachineInstanceMigration<br/>[CR, kubevirt.io/v1]
    participant VC as virt-controller<br/>[Deployment → Pod]
    participant LP2 as virt-launcher-target<br/>[Pod, 目标节点]
    participant VH1 as virt-handler<br/>[DaemonSet → Pod, 源节点]
    participant VH2 as virt-handler<br/>[DaemonSet → Pod, 目标节点]
    participant LP1 as virt-launcher-source<br/>[Pod, 源节点]
    participant Q1 as QEMU-源
    participant Q2 as QEMU-目标
    participant OVN as OVN 控制面

    rect rgb(219,233,249)
        Note over U,LP2: 阶段一：准备（目标 pod 拉起）
        U->>MIG: 创建（virtctl migrate / 节点排空 / 升级驱逐）
        MIG-->>VC: watch 到新 Migration CR
        VC->>VC: 选定目标节点（可调度性/存储可达检查）
        VC->>LP2: 创建目标 virt-launcher pod<br/>QEMU 以 -incoming 模式等待
        LP2-->>VC: Pod Ready
        VC-->>MIG: Phase: Scheduling → Scheduled
    end

    rect rgb(255,242,204)
        Note over MIG,Q1: 阶段二：迁移通道建立 + 预拷贝
        MIG-->>VH1: 源节点 handler 接管执行
        VH1->>VH2: 经 target 节点 migration proxy<br/>建立源→目标控制通道
        VH1->>Q1: libvirt migrateToURI3() 发起迁移
        Q1->>Q2: 连接目标 QEMU（incoming socket）
        loop pre-copy 迭代（KVM bitmap 跟踪脏页）
            Q1->>Q2: 第1轮：全量内存页
            Note right of Q1: 脏页位图置位/取走<br/>guest 全程无感知运行
            Q1->>Q2: 第N轮：仅增量脏页
        end
        Q1->>Q1: 收敛判断<br/>脏页速率 < 拷贝速率<br/>（可选：auto-converve 节流 CPU 强制收敛）
    end

    rect rgb(212,247,212)
        Note over Q1,OVN: 阶段三：切换（stop-and-copy）
        Q1->>Q1: 暂停源 VM（位图冻结）★
        Q1->>Q2: 最后一批脏页 + CPU 寄存器 + 设备状态
        Q2-->>VH2: 目标接管完成，VM 恢复运行
        VH2-->>VC: 上报迁移成功
    end

    rect rgb(232,232,232)
        Note over VC,OVN: 阶段四：收尾（状态与网络迁移）
        VC->>VC: 更新 VMI status.nodeName → 目标节点
        VMI-->>OVN: 逻辑端口绑定迁移至目标 chassis<br/>发送 GARP 刷新 MAC 表
        VC->>LP1: 删除源 virt-launcher pod（源节点内存释放）
        VC-->>MIG: Phase: Succeeded（源/目标 handler 上报）
    end

    Note over Q1,OVN: 共享存储（外部 Ceph RBD）情形：<br/>磁盘零拷贝，两端共挂同一卷；<br/>BlockMigration 情形：此阶段叠加 QEMU drive-mirror 块镜像
```

实时迁移 = CR 触发 → 目标 pod 预置 → handler 对端建链 → QEMU 脏页迭代拷贝 → 停写切换 → VMI 落位新节点 + OVN 端口迁移 → 清理源 pod，其中只有内存/设备状态在流动，共享存储的磁盘始终原地不动。

### 10.6 post-copy 迁移策略的时序调用

post-copy 的时序与 pre-copy 把 "拷贝" 和 "切换" 的顺序整个颠倒：先切换、后补页，目标 VM 带着 "空心内存" 提前开跑，缺哪页向源要哪页。时序图如下（阶段二之后与 pre-copy 完全不同）：

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户/系统
    participant MIG as VirtualMachineInstanceMigration<br/>[CR, kubevirt.io/v1]
    participant VC as virt-controller<br/>[Deployment → Pod]
    participant LP2 as virt-launcher-target<br/>[Pod, 目标节点]
    participant VH1 as virt-handler<br/>[DaemonSet → Pod, 源节点]
    participant VH2 as virt-handler<br/>[DaemonSet → Pod, 目标节点]
    participant LP1 as virt-launcher-source<br/>[Pod, 源节点]
    participant Q1 as QEMU-源<br/>（切换后保持存活）
    participant Q2 as QEMU-目标
    participant OVN as OVN 控制面

    rect rgb(219,233,249)
        Note over U,LP2: 阶段一：准备（与 pre-copy 相同）
        U->>MIG: 创建（需集群允许 allowPostCopy）
        MIG-->>VC: watch
        VC->>LP2: 创建目标 pod（-incoming 等待）
        LP2-->>VC: Ready
        VC-->>MIG: Phase: Scheduled
    end

    rect rgb(255,242,204)
        Note over MIG,Q2: 阶段二：立即切换（几乎不拷内存！）
        MIG-->>VH1: 源 handler 接管
        VH1->>Q1: 发起 post-copy 迁移
        Q1->>Q2: 仅传：CPU 状态 + 设备状态<br/>内存页 ★一页不传★
        Q2->>Q2: 目标 VM 立即恢复运行<br/>（大量 RAM 页处于"缺失"占位状态）
        Q1->>Q2: 建立缺页请求的反向通道<br/>QEMU 注册 userfault 监听
    end

    rect rgb(212,247,212)
        Note over Q1,Q2: 阶段三：按需取页（guest 驱动 + 后台补传 双通道）
        loop guest 访问缺失页（page fault）
            Q2->>Q2: 缺页处理线程拦截，记录该页地址
            Q2->>Q1: 按需请求该页
            Q1->>Q2: 返回页内容
            Q2->>Q2: 填充内存、恢复 guest 该次访问
        end
        par 并行后台通道
            Q1->>Q2: 后台迭代推送剩余页<br/>（避免 guest 把所有页都 fault 一遍）
        and
            Q2->>Q1: 合并已传位图，缩小 fault 范围
        end
    end

    rect rgb(232,232,232)
        Note over VC,OVN: 阶段四：收尾
        Q1->>VH1: 全部页传输完毕（位图清零）
        VH1-->>VC: 上报完成
        VC->>VC: 更新 VMI status.nodeName
        VMI-->>OVN: 端口绑定迁移 + GARP
        VC->>LP1: 删除源 pod（全部内存此刻才释放）
        VC-->>MIG: Phase: Succeeded
    end

    Note over Q1,Q2: 风险窗口：从阶段二切换完成到阶段四之前，<br/>若源节点/源 QEMU 故障 → 缺失页永久丢失 → VM 直接宕机（pre-copy 可回退，post-copy 不可）
```

pre-copy 与 post-copy 的时序对照：

| 维度 | pre-copy | post-copy |
| ----- | ----- | ----- |
| 切换时机 | 脏页收敛之后（可能要跑很多轮） | 几乎立即（通道建好就切） |
| 切换时内存状态 | 两端基本一致 | 目标基本为空，仅骨架状态 |
| 停机时间 | 收敛轮数决定，可能很长 | 极短（几乎无内存要同步） |
| 切换后带宽消耗 | 无 | guest 运行期间持续按需取页 + 后台补传 |
| 源端生命周期 | 切换后即退出 | 保持存活直至全部页传完 |
| 失败语义 | 切换前失败 → 源继续跑，无损失 | **<font color="red">切换后源故障 → VM 宕机，无法回退</font>** |

### 🚚 10.7 设置实施迁移的方式

1️⃣ 针对集群级别设置：HyperConverged CR 实例的 `spec.liveMigrationConfig` 参数

```yaml
#执行 oc edit hco kubevirt-hyperconverged -n openshift-cnv 进行编辑
apiVersion: hco.kubevirt.io/v1beta1
kind: HyperConverged
metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv
...output omitted...
spec:
...output omitted...
  liveMigrationConfig:    #设置集群级别自定义参数
    allowAutoConverge: true
    allowPostCopy: false
...output omitted...
```

2️⃣ 针对指定的项目与虚拟机实例：创建 MigrationPolicy CR 实例

```yaml
# file: prod-database-policy.yaml
apiVersion: migrations.kubevirt.io/v1alpha1
kind: MigrationPolicy
metadata:
  name: prod-database-policy 
spec:
  allowAutoConverge: true    #指定多种实时迁移策略
  allowPostCopy: true
  #completionTimeoutPerGiB: 5    #条件1
  #传输每 GiB 内存数据时的超时时间，默认 150 秒。此处设置 5 秒，目的在于触发 post-copy 迁移策略。
  #bandwidthPerMigration: 60Mi    #条件2
  #传输数据时的带宽限制，默认 0 MiB/s，即不限制带宽。此处设置 60MiB/s，目的在于与前一条件一起触发 post-copy 迁移策略。
  selectors:
    namespaceSelector:    #项目选择器
      kubernetes.io/metadata.name: "scheduling-migrate"    #项目默认字段：项目名称
    virtualMachineInstanceSelector:    #虚拟机实例选择器
      app: "webapp"
```

```bash
$ oc label vmi vm1 app=webapp -n scheduling-migrate
#现有 vm1 虚拟机实例，设置 VMI 标签
#注意：必然是 VMI 设置标签，VM 设置标签无法使迁移策略匹配生效！
```

![migration-policy-label](images/migration-policy-label.png)

```bash
$ oc create -f prod-database-policy.yaml
#创建指定的迁移策略实例

$ virtctl migrate vm1 -n scheduling-migrate
#创建 vm1 虚拟机实例的实时迁移
$ oc get vmim
#查看虚拟机实时迁移的状态
$ oc get vmim <实时迁移对象名称> -n scheduling-migrate -o jsonpath='{.status.migrationState.migrationPolicyName}{"\n"}'
post-copy-policy
#查看实时迁移是否匹配前文定义的迁移策略，此处匹配
$ oc get vmim <实时迁移对象名称> -n scheduling-migrate -o jsonpath='{.status.migrationState.mode}{"\n"}'
PreCopy
#查看实时迁移采用的策略
```

❓ **问题**：通过定义 `allowPostCopy: true`，但是查看迁移模式依然是 PreCopy，那么这两种结果矛盾吗？

先说结论，这种现象不矛盾。此处使用的 allowPostCopy 语义上最容易踩的坑：**它是 "兜底许可"，不是 "模式开关"**。官方文档明确：post-copy 是在 pre-copy 阶段超时未完成时才触发的后备机制，"Post copy mode, when enabled, triggers if the initial pre-copy phase does not complete within the defined timeout"。可参考以下流程：

```plaintext
迁移开始 ──► 永远先以 pre-copy 启动 ★（无例外）
                │
                ├─ 在 completionTimeoutPerGiB 内收敛 → 直接成功，post-copy 永不出现
                │
                └─ 超时未收敛 + allowPostCopy: true → 中途切换 post-copy
```

以上 `allowPostCopy: true` 只是 "允许在收敛失败时切换到 post-copy"，KubeVirt 的迁移总是从 pre-copy 开始；所以迁移刚发起时查询到 pre-copy 是正确行为，不是策略没生效。`allowPostCopy: true` 不等于 "以 post-copy 迁移" —— **<font color="red">迁移永远 pre-copy 起步，post-copy 只是超时后的保命切换</font>**；想看它生效，就 **缩短 completionTimeoutPerGiB** 并给 VM 压出高脏页，等超时点到来（启用上述定义中的条件1与条件2）。

若同时开了 allowAutoConverge，要注意两者关系：auto-converge 是先节流 CPU 尝试收敛，超时后才轮到 post-copy 兜底。

### 10.8 <font color="orange">总结：实时迁移虚拟机的方式</font>

- 1️⃣ 最直观：Web 控制台 `Virtualization` 界面中 `VirtualMachines` 进入对应的虚拟机，在虚拟机的 Action 部分执行 `Compute/Migrate`。
- 2️⃣ 定义 `VirtualMachineInstanceMigration` 对象，再使用 oc crete -f 命令可 **直接** 启动迁移。
- 3️⃣ 直接使用 virtctl migrate <虚拟机实例名称> -n <项目名称> 启动迁移，同时自动创建 `VirtualMachineInstanceMigration` 对象。
- 4️⃣ 最灵活：定义 `MigrationPolicy` 对象，此对象选择匹配 **命名空间** 与 **虚拟机实例**，再使用 virtctl migrate <虚拟机实例名称> -n <项目名称> 启动迁移。

## 问题讨论

1️⃣ 创建虚拟机实例的方法有哪几种？

2️⃣ 虚拟机实例的引导卷有哪些来源？

## 参考文档

- **KVM & virtio**
  - [Introduction to VirtIO technology development and DPU SmartNIC Offload](https://asterfusion.com/blog20230601-en-dpu-virtio/?srsltid=AYCX9vJ9DMY_PdFAMeRaVjk3ef-LfVnN5PtD5pVn-PeWRi2qaLtvehmM)
  - **推荐阅读** 👉 [Deep dive into Virtio-networking and vhost-net | Red Hat Blog](https://www.redhat.com/en/blog/deep-dive-virtio-networking-and-vhost-net)
  - **推荐阅读** 👉 [Introduction to VirtIO | Oracle Linux Blog](https://blogs.oracle.com/linux/introduction-to-virtio)
  - **推荐阅读** 👉 [Introduction to VirtIO, Part 2: Vhost | Oracle Linux Blog](https://blogs.oracle.com/linux/introduction-to-virtio-part-2-vhost)
- **KubeVirt**
  - [Understanding OpenShift Virtualization (KubeVirt) Key Concepts & Best Practices](https://ivolve.io/blog/openshift-virtualization-guide/)
  - **推荐阅读** 👉 [Spawn a Virtual Machine in Kubernetes with kubevirt: A Deep Dive (2023)](https://arthurchiao.art/blog/kubevirt-create-vm/)
  - **推荐阅读** 👉 [Virtual Machines on Kubernetes: Requirements and Solutions (2023)](https://arthurchiao.art/blog/vm-on-k8s/)
  - [Lifecycle | KubeVirt user guide](https://kubevirt.io/user-guide/user_workloads/lifecycle/)
  - [**KubeVirt | GitHub**](https://github.com/kubevirt/kubevirt)
  - [**hyperconverged-cluster-operator | GitHub**](https://github.com/kubevirt/hyperconverged-cluster-operator)
  - [Creating VirtualMachines by using virtctl | KubeVirt user guide](https://kubevirt.io/user-guide/user_workloads/creating_vms/)
- **ODF**
  - [11.4.2. OpenShift Data Foundation 中的动态置备 | Red Hat Docs](https://docs.redhat.com/zh-cn/documentation/red_hat_openshift_data_foundation/4.11/html/deploying_and_managing_openshift_data_foundation_using_google_cloud/dynamic-provisioning-in-openshift-data-foundation_rhodf)
- **OpenShift 虚拟化**
  - [9.9. Manage virtual machine instances | Red Hat Docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html-single/virtualization/virtual-machines#virt-manage-vmis)
  - [OpenShift Virtualization - Example Architectures](https://access.redhat.com/articles/7067871)
- **MTV & OADP**
  - [**Chapter 1. About the Migration Toolkit for Virtualization | Red Hat Docs**](https://docs.redhat.com/en/documentation/migration_toolkit_for_virtualization/2.0/html/installing_and_using_the_migration_toolkit_for_virtualization/about-mtv_mtv)
  - [KOPIA](https://kopia.io/)
  - [velero | GitHub](https://github.com/velero-io/velero)
  - [VELERO](https://velero.io/)
  - 🧪 [Red Hat OpenShift Virtualization: Migrate VMs from VMware vSphere to Red Hat OpenShift Virtualization | GitHub](https://github.com/RedHatQuickCourses/ocpvirt-migration)
- [v1beta1.DataImportCron | KubeVirt user guide](https://kubevirt.io/cdi-api-reference/main/definitions.html#_v1beta1_dataimportcron)
- [containerDisk Workflow Example | KubeVirt user guide](https://kubevirt.io/user-guide/storage/disks_and_volumes/#containerdisk-workflow-example)
- 🤓 [Chapter 12. Live migration | Red Hat Docs](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/virtualization/live-migration)

## 待解决问题

- 默认 Pod 网络中（OVN-Kubernetes CNI 插件实现）：
  - 如何确认 Pod 上的网口与 br-int 集成网桥的对应关系？
  - 跨节点间 Pod 与 Pod 通信流量路径分析？
  - OpenFlow 流表中 Service 如何实现 Endpoint 的负载均衡？
  - internal 类型的 ovn-k8s-mp0 接口如何跨内核空间与用户空间的 OVS br-int 网桥？OVS 中的代码如何实现？
- ovn-k8s-mpX 网口的功能？
- OVS 中的 system/internal/patch 类型功能与内核的关系？
- QEMU 与 KVM 如何分工协作完成虚拟机的实时迁移（脏页追踪、瞬间切换）？bitmap 数据结构的实现？
