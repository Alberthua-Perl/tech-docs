# <img src="images/emoji/llama-logo.jpg" style="width:2%"> Agentic RAG 混合检索知识库体系构建实践

## 文档说明

- 项目目标：本文档作为 *企业内部自建 Agentic RAG 知识库问答查询系统* 的实施参考。
- 项目背景：本项目原定使用 Dify 完成 RAG 应用的构建，但在前期调研和实施过程中发现，Dify 集成的文档分块插件无法更加细粒度地处理复杂地文件格式，并且 Dify 内置 Milvus 数据库不能进行自定义 collection 的设置，对于用户使用灵活度上存在较大限制。
- 项目技术栈：

  | 组件 | 作用 |
  | :--- | :--- |
  | **LlamaIndex** | 文档 → 节点 → 向量 → 检索的一整套抽象 |
  | **Milvus** | 向量数据库，本项目用它同时存储稠密向量和 BM25 稀疏向量 |
  | **SiliconFlow / Qwen3 /DeepSeek** | 线上模型服务，负责嵌入 / 生成 / 重排 / 分类 |
  | **Docling** | 结构感知的 PDF/DOCX/PPTX/HTML 解析器（识别标题、表格） |
  | **FastAPI + uvicorn** | HTTP API 服务器 |
  | **Streamlit** | Web UI |
  | **RAGAS** | 答案质量评估（忠实度、答案相关性、上下文利用率） |
  | **SQLite3** | 记录查询日志、反馈、索引任务事件 |

- 支持的文件类型：`.pdf`, `.docx`, `.doc`, `.md`, `.markdown`, `.txt`, `.rst`, `.json`, `.csv`, `.html`, `.htm`,`.xlsx`, `.xls`, `.pptx`, `.ppt` 等

- <img src="images/emoji/github.png" style="width:2%"> 项目地址：https://github.com/Alberthua-Perl/agentic-mixed-rag

## 文档目录

- [ Agentic RAG 混合检索知识库体系构建实践](#-agentic-rag-混合检索知识库体系构建实践)
  - [文档说明](#文档说明)
  - [文档目录](#文档目录)
  - [🪎 1. 部署材料 \& 版本说明](#-1-部署材料--版本说明)
    - [1.1 主机节点](#11-主机节点)
    - [1.2 运行环境](#12-运行环境)
    - [1.3 部署材料](#13-部署材料)
    - [1.4 账号准备](#14-账号准备)
  - [🥳 2. Agentic RAG 知识库：应用逻辑框架](#-2-agentic-rag-知识库应用逻辑框架)
  - [ 3. Rocky Linux 9.8 安装部署](#-3-rocky-linux-98-安装部署)
  - [💾 4. Agentic RAG 向量数据库：Milvus 部署连接](#-4-agentic-rag-向量数据库milvus-部署连接)
    - [ 4.1 Docker Compose 容器编排工具实施](#-41-docker-compose-容器编排工具实施)
    - [ 4.2 Milvus 向量数据库多容器部署实践](#-42-milvus-向量数据库多容器部署实践)
      - [4.2.1 Standalone 模式：Docker 单容器运行（可选步骤，此处不执行）](#421-standalone-模式docker-单容器运行可选步骤此处不执行)
      - [4.2.2 多容器模式：Docker Compose 运行（本项目中实施）](#422-多容器模式docker-compose-运行本项目中实施)
      - [🎨 4.2.3 使用 zilliz/attu 客户端连接数据库](#-423-使用-zillizattu-客户端连接数据库)
    - [4.3 停止 Milvus 向量数据库](#43-停止-milvus-向量数据库)
  - [ 5. Agentic RAG 应用部署：源代码运行](#-5-agentic-rag-应用部署源代码运行)
    - [ 5.1 Python 开发环境与依赖包设置](#-51-python-开发环境与依赖包设置)
    - [5.2 初始化 Milvus Collections](#52-初始化-milvus-collections)
    - [5.3 编辑 RAG 应用的 .env 环境文件](#53-编辑-rag-应用的-env-环境文件)
    - [ 5.4 Docling 组件准备](#-54-docling-组件准备)
      - [5.4.1 RAG 应用将 PDF 预分类的类型](#541-rag-应用将-pdf-预分类的类型)
      - [5.4.1 $HOME/.cache/huggingface/hub/ 中的 Docling 模型](#541-homecachehuggingfacehub-中的-docling-模型)
      - [5.4.2 rapidocr\_onnxruntime 自带的 OCR 模型](#542-rapidocr_onnxruntime-自带的-ocr-模型)
      - [5.4.3 Docling 各模型的功能](#543-docling-各模型的功能)
      - [5.5.4 能不能省 Docling 各模型占用的 500M 空间？](#554-能不能省-docling-各模型占用的-500m-空间)
    - [🔥 5.5 文件加载 \& 索引创建](#-55-文件加载--索引创建)
      - [5.5.1 具体操作步骤](#551-具体操作步骤)
      - [5.5.2 索引创建常见故障](#552-索引创建常见故障)
    - [🔎 5.6 RAG 知识库检索：在线检索验证](#-56-rag-知识库检索在线检索验证)
      - [5.6.1 在线检索方式 1️⃣：命令行调试 rerank 与 prompt](#561-在线检索方式-1️⃣命令行调试-rerank-与-prompt)
      - [5.6.2 在线检索方式 2️⃣：Web 页面流式输出](#562-在线检索方式-2️⃣web-页面流式输出)
  - [ 6. Agentic RAG 应用调试：SQLite3 数据库中获取日志数据（仅用于调试与排错）](#-6-agentic-rag-应用调试sqlite3-数据库中获取日志数据仅用于调试与排错)
  - [📜 7. 附录](#-7-附录)
    - [✔️ 7.1 本项目 RAG 应用交付前优化](#️-71-本项目-rag-应用交付前优化)
    - [📸 7.2 OCR 快速判断 PDF 文件页面类型](#-72-ocr-快速判断-pdf-文件页面类型)
    - [📈 7.3 RAG 效果评估](#-73-rag-效果评估)
      - [7.3.1 检索环节评估](#731-检索环节评估)
      - [7.3.2 生成环节评估](#732-生成环节评估)
  - [📚 8. 参考链接](#-8-参考链接)

## 🪎 1. 部署材料 & 版本说明

### 1.1 主机节点

> 注意：**<font color="orange">以上表格中的参数请根据实际场景进行更改，以下部署测试过程中均使用表格中的参数进行。</font>**

| 主机名 | 系统角色 | 操作系统 | CPU 数量 | 内存容量 | 存储规划 | IPv4 | Docker | Docker Compose |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| agentic-rag.lab.example.com | **RAG 应用** | Rocky Linux 9.8 | **≥24** | **≥32G** | 250GB 根磁盘 | 192.168.110.X | 29.10.0 | v5.8.0 |
| db-vector.lab.example.com | **Milvus 向量数据库** | Rocky Linux 9.8 | **≥16** | **≥32G** | 250GB 根磁盘 | 192.168.110.Y | 29.10.0 | v5.8.0 |

### 1.2 运行环境

- 笔者采用虚拟机进行开发、测试与部署，建议在真实场景中使用 **裸金属物理机** 部署，当然，使用虚拟机也可部署。
- 本文档的主机运行在 *lab.example.com* 域中，在实际实施过程中请更换为真实的域名。
- agentic-rag 节点运行 RAG 应用，属于 **计算密集型业务**。此应用在处理图形化和扫描件的 PDF 文件时，将调用本地离线的 onnx 格式 **RapidOCR 模型**，此模型会消耗大量计算资源。在纯 CPU 场景中，当上传文件创建索引的过程中会观察到 CPU 负载持续升高，这是一种正常现象。因此，根据表格中的最小建议可增加此节点的 CPU 数量和内存容量。

  ![rag-index-load-average](images/rag-index-load-average.png)

- db-vector 节点上运行的 Milvus 向量数据库至少需要 **8G** 可用内存才能运行，低于此内存 milvus 容器启动失败！
- 各个节点上均设置具有管理员权限的名为 **`runner` 的用户**（装机时已创建），此用户可 sudo 提权，作为 RAG 应用的运行用户。

### 1.3 部署材料

- 链接: https://pan.baidu.com/s/1fGwHF7qXbHmGY8mfUQhSIA
- 提取码: rrie
- 有效期：20261126-20271125（1年）

### 1.4 账号准备

登录 [**硅基流动**](https://cloud.siliconflow.cn/) 站点准备以下资源：

- [x] 注册用户
- [x] 创建 API Key

  ![siliconflow-api-key](images/siliconflow-api-key.png)

- [x] 充值相应金额（可根据业务量自行选择）

  ![siliconflow-alipay](images/siliconflow-alipay.png)

> 以上过程在此处不详细描述，请自行完成。

本项目中采用 **硅基流动** 作为词嵌入（Embedding）、重排序（Rerank）与生成模型的 API 接入站点，模型使用如下：

- [x] 嵌入模型：Qwen/Qwen3-Embedding-8B
- [x] 重排模型：Qwen/Qwen3-Reranker-8B
- [x] 分类模型：Qwen/Qwen3-8B
- [x] 生成模型：deepseek-ai/DeepSeek-V4.1-Flash（Pro/deepseek-ai/DeepSeek-V3.2 模型作为备用）

但请注意，此站点对生成模型的 API 请求有一定限制，会根据不同的用户等级（L0~L5）限制 RPM（每分钟请求数）与 TPM（每分钟 Token 数）。每个模型都有自身对应的 RPM/TPM，可选择较高 RPM/TPM 的模型实现生成。

![api-request-error](images/api-request-error.png)

<center>图例：deepseek-ai/DeepSeek-V4.1-Flash 的 TPM/RPM</center>

**<font color="red">若峰值请求的 Token 超过了 API 限制阈值，将触发 API 请求限流</font>**，报错信息如下所示：

```plaintext
...
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
...
```

笔者在调整为以上模型后暂未出现 API 报错问题。若出现 API 请求限流，可尝试的解决方法：

1️⃣ 更换具有更大 RPM/TPM 的生成模型<br>
2️⃣ 避开流量高峰时段

## 🥳 2. Agentic RAG 知识库：应用逻辑框架

以下内容仅对 RAG 应用做出解释说明，以及本项目中涉及的框架重点，无实际操作部分！

**RAG 应用分块策略**：

| 分块策略 | 策略描述 | 优点 | 缺点 | 适用场景 |
| ----- | ----- | ----- | ----- | ----- |
| 固定分块 | 按照固定字符数分块，例如每 500 个 token 分一块，相邻块的边界处重叠 100 个 token（冗余设计，缓解语义截断问题）。 | 实现简单，速度快。 | 容易拆断句子，破坏语义完整性。 | 简单的 FAQ 文档，对检索精度要求不高。 |
| 递归分块 | 先按段落分块，如果段落太大，再按句子分块，直到分块大小符合要求。 | 尽量保留段落与层级的语义完整性。 | 对于结构复杂的文档，仍然会有语义截断。 | 有层级结构的文档，例如法律手册、金融报告和技术博客等。是大多数 RAG 项目的首选。 |
| 语义分块 | 通过余弦相似性衡量相邻句子的语义关联性。若相似度高，则合为一块；一旦相似度低于下限，即视为语义边界，分为两块。 | 保证每个分块的语义是一致的，极大提升检索准确性。 | 需要计算语义关联性，成本高。 | 长文和深度内容。 |
| 结构分块 | 按照特定的文档结构分块。例如 Markdown 按照标题层级分块；HTML 按照标签层级分块；PDF 按照页或章节分块；代码按照函数、类或包分块。 | 当文档有清晰的结构时，这种结构本身就是天然的语义边界，这种情况下结构分块是最靠谱的。 | 依赖文档有清晰的结构。 | 有特定结构的文档，例如金融或法律等有清晰章节的文档、代码、Makedown、HTML 等。 |
| 父子分块 | 无论是哪种分块策略，都会遇到一个矛盾：小块检索精准但上下文缺失，大块上下文完整但检索不准。父子分块的解题思路是先把文档分成小块，再把小块关联到它的父级段落（大块）。检索时先命中小块，再把对应的父级段落一起放入 Prompt。 | 结合了小块检索精准和大块上下文完整的优势。 | 增加索引内存和多一次关联查询。 | 长文和深度内容。 |

本项目采用 RAG 在线查询 **混合检索分离** 的方式：

- [x] 1️⃣ 构建索引阶段：文档加载 → 分块 → 向量化 + 元数据附加 → 入库
  
  ```plaintext
  文档加载（Load）     → 从文件系统读取 PDF/TXT/MD 到内存
      │
      ▼
  分块（Chunk）        → SentenceSplitter / NodeParser 切分（本项目中采用 LlamaIndex 进行切分）
      │
      ▼
  向量化（Embed）      → Qwen3-Embedding-8B 生成 dense/sparse 向量
      │
      ▼
  元数据附加（Metadata）→ doc_name, page_number, file_type 等
      │
      ▼
  入库（Insert）       → 此时真正写入 Milvus
  ```

- [x] 2️⃣ 在线查询 **混合检索** 阶段：

  ```plaintext
  用户查询
      │
      ▼
  ┌─────────────┐
  │ Agent 分类   │ ──→ 确定 target_collections
  │ (可选)       │
  └─────────────┘
      │
      ▼
  查询嵌入 ──→ dense_vector (4096d) + sparse_vector (BM25)
      │
      ▼
  ┌─────────────────┐
  │ 稠密检索 (ANN)   │ ──┐
  │ COSINE / HNSW   │   ├──→ RRF 融合 ──→ Top-K (如 10)
  │ limit=K×2       │   │     k=60
  └─────────────────┘   │
  ┌─────────────────┐   │
  │ 稀疏检索 (BM25)  │ ──┘
  │ limit=K×2       │
  └─────────────────┘
      │
      ▼
  Rerank (Cross-Encoder / LLM 打分)
      │
      ▼
  Top-N 选择 (如 N=3)
      │
      ▼
  Prompt 组装 ──→ RAG_TEMPLATE + context (Top-N 返回) + query (用户的提问)
      │
      ▼
  LLM 生成答案
      │
      ▼
  引文溯源 ──→ 标注来源文档/页码
      │
      ▼
  评估 / 合规校验 ──→ Faithfulness / Relevance 打分
  ```

  以上过程可参考下图获得更加精确的说明：

  ![rag-hybrid-retrieval-separation-query-arch](images/rag-hybrid-retrieval-separation-query-arch.png)

> 说明：本项目中的 Top-K 和 Top-N 的值在 RAG 应用源代码的 **config/settings.yaml** 文件中设置。

## <img src="images/emoji/rocky.png" style="width:2%"> 3. Rocky Linux 9.8 安装部署

此 RAG 应用部署运行于 Rocky Linux 9.8 操作系统上，因此请预先参考《Rocky Linux 9.8 安装部署交付》文档，根据 “1. 部署材料 & 版本说明” 的要求安装系统节点用于后续操作。

## 💾 4. Agentic RAG 向量数据库：Milvus 部署连接

### <img src="images/emoji/docker-compose.png" style="width:2%"> 4.1 Docker Compose 容器编排工具实施

分别在 agentic-rag 与 db-vector 节点上部署 Docker 与 Docker Compose，步骤如下：

agentic-rag 节点上的操作：

```bash
[root@agentic-rag ~]# vim /etc/yum.repos.d/docker-ce.repo
[docker-ce-stable]
name=Docker CE Stable - $basearch
baseurl=https://mirrors.aliyun.com/docker-ce/linux/centos/$releasever/$basearch/stable
enabled=1
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/docker-ce/linux/centos/gpg
# 编辑 docker-ce 的 repo 软件源

[root@agentic-rag ~]# dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
# 安装 docker-ce 相关软件包
[root@agentic-rag ~]# systemctl enable --now docker.service
# 设置 docker 守护进程开机自启动
[root@agentic-rag ~]# systemctl status --no-pager -l docker.service
[root@agentic-rag ~]# docker version
Client: Docker Engine - Community
 Version:           29.10.0
 API version:       1.57
 Go version:        go1.27.4
 Git commit:        fdd4b8e
 Built:             Mon Nov 16 11:01:31 2026
 OS/Arch:           linux/amd64
 Context:           default
...
[root@agentic-rag ~]# docker compose version
Docker Compose version v5.8.0
# 确认 docker 与 docker compose 版本信息
```

db-vector 节点上执行以上相同的操作并确认版本信息。

### <img src="images/emoji/milvus.png" style="width:8%"> 4.2 Milvus 向量数据库多容器部署实践

Milvus 向量数据库具有两种部署模式：**Standalone 模式**、**多容器模式**。本次项目中采用 **多容器模式** 部署；Standalone 模式仅供参考，此处不使用。

#### 4.2.1 Standalone 模式：Docker 单容器运行（可选步骤，此处不执行）

以 `Milvus Standalone` 模式部署数据库，但采用 [官方脚本](https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh) 无法正确启动 Milvus 数据库，需更改以下内容修复：

![standalone_milvus_bugfix](images/standalone_milvus_bugfix.png)

```bash
$ wget -O standalone_embed.sh https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh
$ mkdir milvus
# 创建 Milvus 数据库目录
$ chmod -R 0777 milvus
# 修改 Milvus 数据库目录权限
$ mv standalone_embed.sh milvus/
$ cd milvus/
$ vim standalone_embed.sh
# 根据上图修改脚本完成部署
$ bash standalone_embed.sh start
Unable to find image 'milvusdb/milvus:2.6-20260516-1d584f5e' locally
2.6-20260516-1d584f5e: Pulling from milvusdb/milvus
7646c8da3324: Already exists
5f94a9591bfb: Pull complete
c17e2914f747: Pull complete
ee4a5c473250: Pull complete
90b5180edda9: Pull complete
c3d515cd17cd: Pull complete
a5626e2c21c5: Pull complete
56391d0d194c: Pull complete
4f4fb700ef54: Pull complete
Digest: sha256:a1cde8304c130d8613c4be60a49f8e4b69ad236e4c08f9dc6df5b80302211c36
Status: Downloaded newer image for milvusdb/milvus:2.6-20260516-1d584f5e
Wait for Milvus Starting...
Start successfully.
To change the default Milvus configuration, add your settings to the user.yaml file and then restart the service.
# 首次启动将拉取 Milvus 数据库容器镜像

$ docker ps --format="table {{ .Names }} {{ .Status }}" | grep milvus
milvus-standalone Up 54 minutes (healthy)
```

#### 4.2.2 多容器模式：Docker Compose 运行（本项目中实施）

db-vector 节点上执行以下步骤完成部署：

```bash
[root@db-vector ~]# mkdir /opt/images
# 创建目录用于存储 Milvus 向量数据库的各个容器镜像

[root@db-vector ~]# mkdir -p /opt/milvus/volumes
# 创建 Milvus 数据库挂载目录
[root@db-vector ~]# chmod -R 0777 /opt/milvus/volumes
[root@db-vector ~]# vim /opt/milvus/milvus-standalone-docker-compose.yml
# 编辑 Milvus 的 docker-compose 定义文件
```

```yaml
# file: /opt/milvus/milvus-standalone-docker-compose.yml
version: '3.5'

services:
  etcd:
    container_name: milvus-etcd-0
    image: quay.io/coreos/etcd:v3.5.25
    environment:
      - ETCD_AUTO_COMPACTION_MODE=revision
      - ETCD_AUTO_COMPACTION_RETENTION=1000
      - ETCD_QUOTA_BACKEND_BYTES=4294967296
      - ETCD_SNAPSHOT_COUNT=50000
    volumes:
      - ${DOCKER_VOLUME_DIRECTORY:-.}/volumes/etcd:/etcd
    command: etcd -advertise-client-urls=http://etcd:2379 -listen-client-urls http://0.0.0.0:2379 --data-dir /etcd
    healthcheck:
      test: ["CMD", "etcdctl", "endpoint", "health"]
      interval: 30s
      timeout: 20s
      retries: 3

  minio:
    container_name: milvus-minio-0
    image: minio/minio:RELEASE.2024-12-18T13-15-44Z
    environment:
      MINIO_ACCESS_KEY: minioadmin
      MINIO_SECRET_KEY: minioadmin
    ports:
      - "9001:9001"
      - "9000:9000"
    volumes:
      - ${DOCKER_VOLUME_DIRECTORY:-.}/volumes/minio:/minio_data
    command: minio server /minio_data --console-address ":9001"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3

  standalone:
    container_name: milvus-standalone-0
    image: milvusdb/milvus:v2.6.16
    command: ["milvus", "run", "standalone"]
    security_opt:
    - seccomp:unconfined
    environment:
      ETCD_ENDPOINTS: etcd:2379
      MINIO_ADDRESS: minio:9000
      MQ_TYPE: woodpecker
    volumes:
      - ${DOCKER_VOLUME_DIRECTORY:-.}/volumes/milvus:/var/lib/milvus
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9091/healthz"]
      interval: 30s
      start_period: 90s
      timeout: 20s
      retries: 3
    ports:
      - "19530:19530"
      - "9091:9091"
    depends_on:
      - "etcd"
      - "minio"

networks:
  default:
    name: milvus
```

从百度网盘分别下载以下容器镜像包：

- [x] **attu-v2.6.tar**
- [x] **etcd-v3.5.25.tar**
- [x] **milvus-v2.6.16.tar**
- [x] **minio-RELEASE-2024-12-18T13-15-44Z.tar**

将它们上传存放于 db-vector 节点的 /opt/images 目录中，执行以下步骤导入与验证容器镜像：

```bash
[root@db-vector ~]# cd /opt/images/
[root@db-vector images]# ls -h
attu-v2.6.tar  etcd-v3.5.25.tar  milvus-v2.6.16.tar  minio-RELEASE-2024-12-18T13-15-44Z.tar
# 查看容器镜像文件是否就绪

[root@db-vector images]# for IMAGE in $(ls); do echo "Importing $IMAGE ..."; docker load -i $IMAGE; done
Importing attu-v2.6.tar ...
Loaded image: zilliz/attu:v2.6
Importing etcd-v3.5.25.tar ...
Loaded image: quay.io/coreos/etcd:v3.5.25
Importing milvus-v2.6.16.tar ...
Loaded image: milvusdb/milvus:v2.6.16
Importing minio-RELEASE-2024-12-18T13-15-44Z.tar ...
Loaded image: minio/minio:RELEASE.2024-12-18T13-15-44Z
# 加载容器镜像至 docker 缓存中

[root@db-vector images]# docker images    # 验证容器镜像已加载
...
IMAGE                                      ID             DISK USAGE   CONTENT SIZE   EXTRA
milvusdb/milvus:v2.6.16                    56bbd1c44849       1.85GB          918MB
minio/minio:RELEASE.2024-12-18T13-15-44Z   cd8de3bc8037        360MB          179MB
quay.io/coreos/etcd:v3.5.25                ced90a354942        135MB         66.2MB
zilliz/attu:v2.6                           5dba844da9d2        834MB          399MB
```

启动 Milvus 数据库：

```bash
[root@db-vector ~]# cd /opt/milvus/
[root@db-vector milvus]# docker compose -f ./milvus-standalone-docker-compose.yml up -d
WARN[0000] /opt/milvus/milvus-standalone-docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] up 4/4
 ✔ Network milvus                Created                                           0.0s
 ✔ Container milvus-minio-0      Started                                           0.5s
 ✔ Container milvus-etcd-0       Started                                           0.3s
 ✔ Container milvus-standalone-0 Started                                           0.6s
# 启动初期，多个容器处于 Starting 阶段，等待若干分钟后再查询各个容器状态。

[root@db-vector milvus]# docker ps --format='table {{.Names}}\t{{.Status}}\t{{.Ports}}'
NAMES               STATUS                   PORTS
milvus-standalone-0 Up 15 minutes (healthy)  0.0.0.0:9091->9091/tcp, [::]:9091->9091/tcp, 0.0.0.0:19530->19530/tcp, [::]:19530->19530/tcp
milvus-etcd-0       Up 15 minutes (healthy)  2379-2380/tcp
milvus-minio-0      Up 15 minutes (healthy)  0.0.0.0:9000-9001->9000-9001/tcp, [::]:9000-9001->9000-9001/tcp
# 查看 Milvus 数据库各组件容器运行状态
```

#### 🎨 4.2.3 使用 zilliz/attu 客户端连接数据库

db-vector 节点上运行 attu 容器用以连接向量数据库：

```bash
[root@db-vector milvus]# export MILVUS_HOST_IP=192.168.110.11    <-- 务必修改
#‼️务必修改为实际环境中的 IP 地址，此处仅作示范‼️
# 注意：此处将数据库与 attu 容器部署在同一节点，也可以部署在不同节点上。

[root@db-vector milvus]# docker run -d --name attu0 -p 8000:3000 -e MILVUS_URL=http://${MILVUS_HOST_IP}:19530 zilliz/attu:v2.6
f68dadb2aa337a76a08f93fc3d933a3e7eb3229e5e39fd0ef9025f47eed56263
# 启动 attu 容器
[root@db-vector milvus]# docker ps --format='table {{.Names}}\t{{.Status}}\t{{.Ports}}' | grep attu0
attu0                 Up 14 seconds            0.0.0.0:8000->3000/tcp, [::]:8000->3000/tc
# 查看 attu 容器状态
```

启动浏览器输入 attu 容器所在节点 IP 地址与端口，此处为 `http://192.168.110.11:8000`，查看与 Milvus 向量数据库的连接状态：

![attu-connect-milvus-1](images/attu-connect-milvus-1.png)

![attu-connect-milvus-2](images/attu-connect-milvus-2.png)

另一种 Milvus 数据库连接测试方式：

```bash
[root@db-vector milvus]# curl http://192.168.110.11:9091/healthz; echo
OK
```

### 4.3 停止 Milvus 向量数据库

```bash
[root@db-vector ~]# docker compose -f /opt/milvus/milvus-standalone-docker-compose.yml stop
```

## <img src="images/emoji/langchain.png" style="width:3%"> 5. Agentic RAG 应用部署：源代码运行

从百度网盘下载 **agentic-mixed-rag.tgz** 应用压缩包后，将其上传存放于 agentic-rag 节点的 runner 用户家目录中。

```bash
[runner@agentic-rag ~]$ tar -zxf agentic-mixed-rag.tgz
# 解压应用压缩包并切换至应用目录中
```

### <img src="images/emoji/python.png" style="width:2%"> 5.1 Python 开发环境与依赖包设置

1️⃣ 安装 uv 多 Python 版本运行环境：

```bash
[runner@agentic-rag ~]$ wget https://rh-course-materials.oss-cn-hangzhou.aliyuncs.com/uv_install.sh
# 拉取 uv 安装脚本（笔者的阿里云 OSS）
[runner@agentic-rag ~]$ chmod +x uv_install.sh
# 设置脚本可执行权限

[runner@agentic-rag ~]$ ./uv_install.sh
downloading uv 0.12.7 x86_64-unknown-linux-gnu
installing to /home/runner/.local/bin
  uv
  uvx
everything's installed!
# 运行安装 uv 运行环境

[runner@agentic-rag ~]$ uv python install 3.12.3
Installed Python 3.12.3 in 1m 18s
 + cpython-3.12.3-linux-x86_64-gnu (python3.12)
# 安装 Python 3.12.3 版本（RAG 应用依赖的模块对应的 Python 版本）
[runner@agentic-rag ~]$ uv python find
/home/runner/.local/share/uv/python/cpython-3.12-linux-x86_64-gnu/bin/python3.12
# 当前使用的 Python 版本
```

2️⃣ 安装 RAG 应用依赖的 python 模块：

```bash
[runner@agentic-rag ~]$ cd agentic-mixed-rag/
# 切换至 RAG 应用目录中

[runner@agentic-rag agentic-mixed-rag]$ uv venv .rag-runtime --python 3.12.3
Using CPython 3.12.3
Creating virtual environment at: .rag-runtime
Activate with: source .rag-runtime/bin/activate
# 创建 RAG 应用虚拟运行环境
[runner@agentic-rag agentic-mixed-rag]$ source .rag-runtime/bin/activate
# 激活 RAG 应用虚拟运行环境
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python --version
Python 3.12.3
# 查看当前使用的 Python 版本

(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ uv pip install -r requirements.txt --index-url https://mirrors.aliyun.com/pypi/simple
Using Python 3.12.3 environment at: .rag-runtime
Resolved 241 packages in 8.21s
      Built rouge-score==0.1.2                                                                                          Prepared 240 packages in 2m 58s
Installed 241 packages in 1.74s
 + absl-py==2.5.1
 + accelerate==1.16.0
 + aiohappyeyeballs==2.7.1
 + aiohttp==3.14.5
 + aiosignal==1.4.0
 + aiosqlite==0.22.1
 + altair==6.3.0
 + annotated-doc==0.0.7
 + annotated-types==0.8.0
 + anyio==4.16.0
...
# 指定要求文件与模块仓库源，等待安装完成。
```

### 5.2 初始化 Milvus Collections

确认所用的各模型与向量数据库中定义的向量维度：

![siliconflow-model-square](images/siliconflow-model-square.png)

💥 如上图所示，硅基流动模型广场中对 Qwen3 模型的说明，**<font color="red">嵌入模型与重排序模型的向量维度需要保持一致</font>**。因此，如果更改 **`config/settings.yaml`** 应用配置文件中的 **`api.model_embedding`**、**`api.model_rerank`** 参数后，一定要修改 **`dense_dim`** 向量维度参数！

> 说明：当前项目中无需改动此配置文件，保持默认使用即可！

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ vim config/settings.yaml
# Agentic RAG - 全 Qwen3 线上模型配置

# 线上模型 API 配置 (通过环境变量或 .env 注入)
api:
  # 硅基流动平台
  provider: "siliconflow"  # siliconflow (OpenAI 兼容)
  base_url: "${API_BASE_URL}"  # 线上 API 地址
  api_key: "${API_KEY}"  # 从环境变量读取
  model_embedding: "Qwen/Qwen3-Embedding-8B"  # 嵌入模型
  model_generation: "deepseek-ai/DeepSeek-V4.1-Flash"  # 生成模型（注意模型 RPM/TPM 是否会限制生成返回）
  #model_generation: "Pro/deepseek-ai/DeepSeek-V3.2"  # 生成模型
  model_rerank: "Qwen/Qwen3-Reranker-8B"  # 重排模型 (LLM 回退)
  model_classifier: "Qwen/Qwen3-8B"  # 分类模型

  # 请求参数
  timeout: 60
  max_retries: 3
  retry_delay: 1.0

# Milvus 配置
# 注意：不同的 Embedding 与 Rerank 模型的维度不同，更改模型后需更新 dense_dim
milvus:
  host: "${MILVUS_HOST:-localhost}"
  port: 19530
  user: ""
  password: ""
  collections:
    documents:
      description: "技术文档"
      dense_dim: 4096    # 对应嵌入、重排序模型的向量维度初始化数据库的 collection
      sparse_dim: 50000
    projects:
      description: "项目案例"
      dense_dim: 4096    # 如上所述
      sparse_dim: 50000
    questions:
      description: "常见疑难"
      dense_dim: 4096    # 如上所述
      sparse_dim: 50000
...
```

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python main.py init    # 初始化 collection
Initializing Milvus collections...
/home/runner/agentic-mixed-rag/src/ingestion/index_manager.py:187: PyMilvusDeprecationWarning: `connections.has_connection` is an ORM-style PyMilvus API and will be removed in PyMilvus 3.1. Use `MilvusClient` instead.
  if not connections.has_connection("default"):
/home/runner/agentic-mixed-rag/src/ingestion/index_manager.py:188: PyMilvusDeprecationWarning: `connections.connect` is an ORM-style PyMilvus API and will be removed in PyMilvus 3.1. Use `MilvusClient` instead.
  connections.connect(
/home/runner/agentic-mixed-rag/src/ingestion/index_manager.py:243: PyMilvusDeprecationWarning: `utility.has_collection` is an ORM-style PyMilvus API and will be removed in PyMilvus 3.1. Use `MilvusClient` instead.
  if utility.has_collection(collection_name):
Initialized Milvus collection: documents (技术文档) with BM25 sparse
Initialized Milvus collection: projects (项目案例) with BM25 sparse
Initialized Milvus collection: questions (常见疑难) with BM25 sparse
  ✓ documents created
  ✓ projects created
  ✓ questions created
Done.
# 忽略输出返回中的 Warning，这是模块或函数将 deprecated 的信息，与执行过程无关！
```

验证初始化 collection 的两种方式（任选一种即可）：

1️⃣ 方式1：在浏览器中查看已初始化的 collection

![attu-connect-milvus-3](images/attu-connect-milvus-3.png)

2️⃣ 方式2：采用 **pymilvus 模块** 连接验证

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ ipython
Python 3.12.3 (main, Apr 15 2024, 18:25:56) [Clang 17.0.6 ]
Type 'copyright', 'credits' or 'license' for more information
IPython 9.18.1 -- An enhanced Interactive Python. Type '?' for help.
Tip: Use the IPython.lib.demo.Demo class to load any Python script as an interactive demo.

In [1]: from pymilvus import MilvusClient

In [2]: client = MilvusClient(uri="http://192.168.110.11:19530",db_name="default")

In [3]: print(client.list_collections())
['documents', 'projects', 'questions']

In [4]: exit()
```

### 5.3 编辑 RAG 应用的 .env 环境文件

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ vim .env
# Agentic RAG 环境变量配置

# API 配置 (必填) - 硅基流动 SiliconFlow
API_BASE_URL=https://api.siliconflow.cn/v1
API_KEY=sk-xxxxxxxx           # 修改处1：修改为 “1.4 账号准备” 的 API_KEY

# Milvus 配置 (必填)
MILVUS_HOST=192.168.110.11    # 修改处2：修改为实际的 Milvus 向量数据库所在的主机地址
MILVUS_PORT=19530

# 可选配置
LOG_LEVEL=INFO
DEBUG=false

# HTTP API 服务
RAG_API_KEY=change-me-to-a-strong-random-key
RAG_API_PORT=8010
```

### <img src="images/emoji/duck.png"  style="width:2%"> 5.4 Docling 组件准备

💥 注意：**5.4 Docling 组件准备** 此部分无需从 HuggingFace 模型仓库下载准备，可从百度网盘下载 **huggingface.tgz** 压缩包，将其上传至 agentic-mixed-rag 节点的 runner 用户家目录 /home/runner/ 中，命令操作仅以下内容：

```bash
[runner@agentic-rag ~]$ tar -zxf huggingface.tgz -C ~/.cache
[runner@agentic-rag ~]$ cd ~/.cache
[runner@agentic-rag .cache]$ ls huggingface/
hub  modules  stored_tokens  token  xet
```

#### 5.4.1 RAG 应用将 PDF 预分类的类型

使用 python 命令行进行索引创建时，将 PDF 如下分类：

- 全部页面都有足够文本、且无有效图像：text 类型，直接分析版面文字，不启用 RapidOCR。
- 无文本层页占比超过阈值（纯图像/扫描件）：scanned 类型，启用 RapidOCR。
- 部分页面包含图像（如图表页/截图页）：mixed 类型，启用 RapidOCR。

为了让 Docling 能有效识别 PDF 版面组织、表格化结构以及 OCR 扫描图格式，需要准备以下相关 **模型** 与 **模块**：

#### 5.4.1 $HOME/.cache/huggingface/hub/ 中的 Docling 模型

- **版面检测模型**：`models--docling-project--docling-layout-heron`
- **TableFormer 等结构识别模型**：`models--docling-project--docling-models`

这些模型不随 requirements.txt 文件中指定的 docling 模块一起安装，而是首次调用 docling 模块的 DocumentConverter 时通过 huggingface_hub 从 HF 上按需下载，或者用 docling 自带的 CLI 一次性预拉取到 HF 的标准缓存目录（$HF_HOME/hub，默认就是 ~/.cache/huggingface/hub/）。两种做法：

1️⃣ **方式 A — 预下载（推荐，离线/生产环境）**：

```bash
[runner@agentic-rag agentic-mixed-rag]$ source .rag-runtime/bin/activate
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ uv pip install "docling>=1.0.0"
# 若未安装成功，使用此命令安装。
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ docling-tools models download layout tableformer
# 推荐用法：拉取所需模型
```

> 拉取 Docling 的全部模型可使用此命令：docling-tools models download

2️⃣ **方式 B — 首次运行时自动下载**：

只要 docling 模块装好，并且机器能访问 huggingface.co（或设置了镜像 HF_ENDPOINT=https://hf-mirror.com），第一次跑 DocumentConverter().convert(pdf) 时 docling 会自己把上面那两个 repo snapshot_download 下来，结果就在目录结构 models--<org>--<repo>/snapshots/<commit>/… 中。

```bash
[runner@agentic-rag ~]$ ls ~/.cache/huggingface/hub/
CACHEDIR.TAG                                            models--gpt2
models--docling-project--CodeFormulaV2                  models--mistralai--Mistral-7B-v0.1
models--docling-project--docling-layout-heron           models--moonshotai--Kimi-K2.6
models--docling-project--docling-models                 models--Qwen--Qwen3-8B
models--docling-project--DocumentFigureClassifier-v2.5  version.txt
```

> 提示：国内连接网络经常超时而导致下载失败，因此这些模型已包含在 huggingface.tgz 压缩包中。

指定缓存位置可以设置 HF_HOME 或 HF_HUB_CACHE；离线运行时设 HF_HUB_OFFLINE=1。

#### 5.4.2 rapidocr_onnxruntime 自带的 OCR 模型

RapidOCR 的检测/方向分类/识别三个 ONNX 模型是直接打包在 wheel 中，不需要额外从网上下载：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ uv pip install "onnxruntime>=1.16.0"
# 安装 ONNX 运行时后端用于运行 onnx 格式的模型
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ uv pip install "rapidocr_onnxruntime>=1.4.0"
# OCR 本体，模型跟随一起装，由 onnxruntime 后端运行。
```

装完模型文件位于 site-packages/rapidocr_onnxruntime/models/（det/cls/rec 三个 .onnx），Docling 探测到 rapidocr_onnxruntime 可 import 就会启用它，全程离线可用。**<font style="color:red">GPU 加速可换成 onnxruntime-gpu</font>**。

#### 5.4.3 Docling 各模型的功能

Docling 的 PDF 处理是三层流水线，各司其职：

| 层 | 模型 | 位置 | 作用 |
| ----- | ----- | ----- | ----- |
| 1️⃣ 版面分析 | **docling-layout-heron (164M)** | $HOME/.cache/huggingface/hub/models--docling-project--docling-layout-heron | 在每页图像上画框：识别哪块是 title / section_header / paragraph / table / picture / page_header。这是 "结构感知分块" 和 section_path 之所以能生效的根本原因。 |
| 2️⃣ 表格结构 | **docling-models/tableformer (342M)** | $HOME/.cache/huggingface/hub/models--docling-project--docling-models/snapshots/.../model_artifacts/tableformer/fast/, accurate/ | 拿到 "这块是表格" 的框后，进一步识别表格的行列结构（哪几个单元格属于同一行、跨列合并等），才有 export_to_markdown() 里正确的 markdown 表格。 |
| 3️⃣ 文字识别 | **rapidocr PP-OCRv6 (~10M，随包带)** | .rag-runtime/lib/.../rapidocr/models/ | 仅在文本抽取失败时（图片型 PDF、扫描件）才被调用，从像素里识别文字。 |

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ tree ~/.cache/huggingface/hub/models--docling-project--docling-models/snapshots/fc0f2d45e2218ea24bce5045f58a389aed16dc23/model_artifacts/
/home/runner/.cache/huggingface/hub/models--docling-project--docling-models/snapshots/fc0f2d45e2218ea24bce5045f58a389aed16dc23/model_artifacts/
└── tableformer
    ├── accurate
    │   ├── tableformer_accurate.safetensors
    │   └── tm_config.json
    └── fast
        ├── tableformer_fast.safetensors
        └── tm_config.json

3 directories, 4 files

(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ tree .rag-runtime/lib/python3.12/site-packages/rapidocr/models
.rag-runtime/lib/python3.12/site-packages/rapidocr/models
├── ch_ppocr_mobile_v2.0_cls_mobile.onnx
├── PP-OCRv6_det_small.onnx
└── PP-OCRv6_rec_small.onnx

0 directories, 3 files
```

也就是说：

- 文本型 PDF：层 1️⃣+2️⃣ 用到，层 3️⃣ 不用。
- 扫描/图片 PDF：层 1️⃣+2️⃣+3️⃣ 都用。

RapidOCR 只负责第三步 "字变文本"，替代不了前两步。

测试扫描件时输出的这行：Loading weights: 100%|██████████| 770/770 [00:00<00:00, 2697.47it/s]

就是 tableformer 加载权重（770 层）—— 即使那份测试 PDF 没有表格，只要 do_table_structure=True，模型就会被加载做 "这一页里有没有表格" 的检测。RapidOCR 那三个 .onnx 加载在它上面几行，是另外一码事。

#### 5.5.4 能不能省 Docling 各模型占用的 500M 空间？

理论上可以，代价明显：

- 删 docling-layout-heron（164M）：Docling 的 StandardPdfPipeline 强依赖 layout 模型；删了会直接报错、fallback 到 PyMuPDF，这样就丧失了 "结构感知分块 + section_path + 表格识别" 的能力。
- 删 docling-models/tableformer（342M）：如果设置 pipeline_options.do_table_structure = False，可以不加载它。但那样 Docling 不会输出表格结构，"表格双表示" 也就无从谈起。表格 chunk 会变成一段没格式的文字流。
- 删 rapidocr 模型：随包发布，删了下次 uv pip install rapidocr_onnxruntime 又安装回来。

建议保留现状。三层加起来约 500M，对比它们提供的能力（结构感知 + 表格结构 + OCR）非常有效。

### 🔥 5.5 文件加载 & 索引创建

> 重要：RAG 应用 Web 页面中也预留了从 Web 端启用或禁用文件加载的方式，但此方式需要管理员用户启用！**普通用户在 Web 页面中只进行检索查询。**

RAG 应用目录 agentic-mixed-rag 中已预创建三个目录：

| 目录名称 | Milvus 中对应的 collection | 功能分类 |
| ----- | ----- | ----- |
| **技术文档** | documents | 官方文档、实施与维护手册、常规技术文章 |
| **项目案例** | projects | 项目的实施落地、后期维护等的手册与文档 |
| **常见疑难** | questions | 日常与项目中发现的或用户告知的故障排除文档 |

#### 5.5.1 具体操作步骤

1️⃣ 同步外部文件至任意上述目录中：以同步至 *技术文档* 目录为例

![file-upload-1](images/file-upload-1.png)

2️⃣ python 命令行加载文件、创建索引与插入数据库：

**此步骤将消耗较多的 CPU 资源（如 “1.2 运行环境” 描述），同时会根据上传文件的数量决定整个索引时间的长度。笔者大量测试 PDF 格式文件，其他格式如 doc、docx、html、md 格式等也可自行加载索引。**

主要耗时的原因集中在以下两个方面：

- [x] 主要耗时：PDF 文件中是否包含 OCR 图像页面，是否加载 RapidOCR 模型权重。
- [x] 次要耗时：Embedding 过程中 LlamaIndex 将向量插入 collection 的节点。

笔者已测试将 *纯文字（包括中英文混排）PDF 文件*、*纯扫描 PDF 文件*、*文字混合扫描页面的 PDF 文件* 上传创建索引测试，共计 **<font color="red">超过 4500 页</font>**，总耗时在 **4 小时 30 分钟左右**，其中单个文件 1600 多页耗时 2 小时左右，以上测试数据仅供参考。

python 命令行使用方法：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python main.py index --dir . --collection documents --batch-size 3
# --dir 选项：指定从当前应用目录中上传
# --collection 选项：指定上传文档对应的 collection（参考上述表格）
# --batch-size 选项：默认配置为 5 个文档作为一个批次，可自定义一批次上传文档的数量。
#                   如果在目录中超过 5 个文档，比如技术文档目录中有 9 个文档，那么第一批次上传 5 个文档，
#                   第二批次上传 4 个文档，直至全部上传为止。
```

文件加载、创建索引、入库过程示例：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python main.py index --dir . --collection documents
...
Initialized Milvus collection: documents (技术文档) with BM25 sparse
Initialized Milvus collection: projects (项目案例) with BM25 sparse
Initialized Milvus collection: questions (常见疑难) with BM25 sparse
Found 6 files in ./技术文档
Processing batch 1: 5 files    # 第一批次 5 个文件
Loading 技术文档/Beginning Programming With Python - For Dummies（菜鸟的Python编程）.pdf with PDFLoader
PDFLoader: 技术文档/Beginning Programming With Python - For Dummies（菜鸟的Python编程）.pdf 判定为 mixed（411 页，图像页 164），启用 OCR（后端 rapidocr）    # 扫描 PDF 页面，识别部分页面具有图像层，部分只有文字层。同样需要启用 OCR。
2026-11-23 09:46:28,617 - RapidOCR - INFO: Using engine_name: onnxruntime    # 启用本地 RapidOCR 图像识别模型
2026-11-23 09:46:28,632 - RapidOCR - INFO: File exists and is valid: /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/PP-OCRv6_det_small.onnx
2026-11-23 09:46:28,633 - RapidOCR - INFO: Using /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/PP-OCRv6_det_small.onnx
2026-11-23 09:46:28,713 - RapidOCR - INFO: Using engine_name: onnxruntime
2026-11-23 09:46:28,714 - RapidOCR - INFO: File exists and is valid: /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/ch_ppocr_mobile_v2.0_cls_mobile.onnx
2026-11-23 09:46:28,714 - RapidOCR - INFO: Using /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/ch_ppocr_mobile_v2.0_cls_mobile.onnx
2026-11-23 09:46:28,761 - RapidOCR - INFO: Using engine_name: onnxruntime
2026-11-23 09:46:28,790 - RapidOCR - INFO: File exists and is valid: /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/PP-OCRv6_rec_small.onnx
2026-11-23 09:46:28,790 - RapidOCR - INFO: Using /home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/rapidocr/models/PP-OCRv6_rec_small.onnx
Loading weights: 100%|█████████████████████████████████████████████████████████████████████████████████████████| 770/770 [00:00<00:00, 2514.93it/s]    # 加载模型权重
Loading 技术文档/Head First Python（深入浅出python）.pdf with PDFLoader
PDFLoader: 技术文档/Head First Python（深入浅出python）.pdf 判定为 mixed（494 页，图像页 343），启用 OCR（后端 rapidocr）
2026-11-23 10:04:06,999 - RapidOCR - WARNING: The text detection result is empty
...
2026-11-23 10:13:01,255 - RapidOCR - WARNING: The text detection result is empty
RapidOCR returned empty result!
RapidOCR returned empty result!
RapidOCR returned empty result!
2026-11-23 10:13:57,876 - RapidOCR - WARNING: The text detection result is empty
RapidOCR returned empty result!
Loading 技术文档/Learning Python 3.3 and 2.7（5th Edition）.pdf with PDFLoader
PDFLoader: 技术文档/Learning Python 3.3 and 2.7（5th Edition）.pdf 判定为 mixed（1594 页，图像页 32），启用 OCR（后端 rapidocr）
/home/godev/backup/github.com/agentic-mixed-rag/.rag-runtime/lib/python3.12/site-packages/docling_core/types/doc/document.py:3045: UserWarning: Table cell bbox coordinate t on page 1577 is outside page bounds: value=-17.719128876924522 < lo=0.0; clamping to 0.0
  cell.bbox = self._clamp_bbox_to_page(
Loading 技术文档/Programming Python（OREILLY 大蟒蛇书 2010年原书第4版）.pdf with PDFLoader
PDFLoader: 技术文档/Programming Python（OREILLY 大蟒蛇书 2010年原书第4版）.pdf 判定为 mixed（1628 页，图像页 237），启用 OCR（后端 rapidocr）
Loading 技术文档/Python 3.3官方入门指南.pdf with PDFLoader
PDFLoader: 技术文档/Python 3.3官方入门指南.pdf 判定为 mixed（91 页，图像页 10），启用 OCR（后端 rapidocr）
Processing batch 2: 1 files
Loading 技术文档/Python 3程序开发指南（2011年原书第2版）.pdf with PDFLoader
PDFLoader: 技术文档/Python 3程序开发指南（2011年原书第2版）.pdf 判定为 scanned（535 页，图像页 532），启用 OCR（后端 rapidocr）
Loaded 5611 documents from ./技术文档    # 所有文档上传完成进行索引
Indexing 5611 documents to documents
Split into 5661 nodes (pre_chunked=5611, raw=0)
Inserted batch 1: 4 nodes
Inserted batch 2: 4 nodes
Inserted batch 3: 4 nodes
Inserted batch 4: 4 nodes
Inserted batch 5: 4 nodes
...
Inserted batch 1413: 4 nodes
Inserted batch 1414: 4 nodes
Inserted batch 1415: 4 nodes
Inserted batch 1416: 1 nodes
[13:12:22] 索引完成 collection=documents 目录=./技术文档 (6/6 成功)
[13:12:22] [成功] Beginning Programming With Python - For Dummies（菜鸟的Python编程）.pdf (docs=613，已归档 → archives/技术文档/Beginning Programming With Python - For Dummies（菜鸟的Python编程）.pdf)
[13:12:22] [成功] Head First Python（深入浅出python）.pdf (docs=586，已归档 → archives/技术文档/Head First Python（深入浅出python）.pdf)
[13:12:22] [成功] Learning Python 3.3 and 2.7（5th Edition）.pdf (docs=1896，已归档 → archives/技术文档/Learning Python 3.3 and 2.7（5th Edition）.pdf)
[13:12:22] [成功] Programming Python（OREILLY 大蟒蛇书 2010年原书第4版）.pdf (docs=1830，已归档 → archives/技术文档/Programming Python（OREILLY 大蟒蛇书 2010年原书第4版）.pdf)
[13:12:22] [成功] Python 3.3官方入门指南.pdf (docs=213，已归档 → archives/技术文档/Python 3.3官方入门指南.pdf)
[13:12:22] [成功] Python 3程序开发指南（2011年原书第2版）.pdf (docs=473，已归档 → archives/技术文档/Python 3程序开发指南（2011年原书第2版）.pdf)
[13:12:22] 开始 2026-11-23 09:46:27 → 结束 2026-11-23 13:12:22，总耗时 12355.45s（加载 9580.97s + 索引 2774.49s） | 成功 6，失败 0
```

文件加载，索引成功或失败均会在最后给出每个文档的统计信息，以及总消耗时间。索引完成的文件将被归档至当前目录的 **./archives/** 的对应目录中，此目录可查看历史归档的文件。**RapidOCR 模型的权重在一次索引过程中只需加载一次，因此，即使上传 6 个文件也依然只加载一次权重。**

#### 5.5.2 索引创建常见故障

向量数据库 collection 初始化维度与 Embedding 模型维度不一致导致的向量数据插入报错失败！

```plaintext
...
Loaded 1415 documents from ./技术文档
Indexing 1415 documents to documents
Split into 1432 nodes (pre_chunked=1415, raw=0)
2026-11-23 23:56:03,556 [ERROR][_log_rpc_error]: RPC error: [insert_rows], <MilvusException: (code=65535, message=the length(5120) of float data should divide the dim(4096))>, <elapsed:25.5ms>
...
```

### 🔎 5.6 RAG 知识库检索：在线检索验证

#### 5.6.1 在线检索方式 1️⃣：命令行调试 rerank 与 prompt

python 命令行使用方法：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/debug_query.py "询问的问题" --collections <查询的collection>
```

命令行检索示例：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/debug_query.py "ELF 文件是什么？" --collections documents
====================================================================================================
QUERY: ELF 文件是什么？
query_type=user_specified  collections=['documents']  rationale=cli override
====================================================================================================
...
Initialized Milvus collection: documents (技术文档) with BM25 sparse
Initialized Milvus collection: projects (项目案例) with BM25 sparse
Initialized Milvus collection: questions (常见疑难) with BM25 sparse
[retrieve] collections=['documents'], candidates=20, time_ms=3380
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
Batch rerank failed: RetryError[<Future at 0x7fc5ed273380 state=finished raised HTTPError>], fallback to default scores.
[rerank] candidates=20, top_n=10, time_ms=3151
====================================================================================================
RERANKED CANDIDATES  (count=10)
====================================================================================================

[#1] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=8
     text_len=1018 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 8, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "1.1 介绍"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
1.1 介绍
本章描述 ELF 文件的格式。 ELF ，即 Executable and Linking Format ，译为'可 执行可连接格式'，具有这种格式的文件称为 ELF 文件。
ELF 规范中把 ELF 文件宽泛地称为'目标文件 (object file) '，这与我们平时的 理解不同。一般地，我们把经过编译但没有连接的文件 ( 比如 Unix/Linux 上的 .o 文 件 ) 称为目标文件，而 ELF 文件仅指连接好的可执行文件；在 ELF 规范中，所有符 合 ELF 格式规范的都称为 ELF 文件，也称为目标文件，这两个名字是相同的，而 经过编译但没有连接的文件则称为'可重定位文件 (relocatable file) '或'待重定位 文件 (relocatable file) '。本文采用与此规范相同的命名方式，所以当提到可重定位 文件时，一般可以理解为惯常所说的目标文件；而提到目标文件时，即指各种类型 的 ELF 文件。
目标文件 /ELF 文件主要分为以下三种类型：
可重定位文件 (relocatable file) ，用于与其它目标文件进行连接以构建可执行 文件或动态链接库。可重定位文件就是常说的目标文件，由源文件编译而成，但还 没有连接成可执行文件。在 UNIX 系统下，一般有扩展名 '.o' 。之所以称其为'可 重定位'，是因为在这些文件中，如果引用到其它目标文件或库文件中定义的符号 （变量或者函数）的话，只是给出一个名字，这里还并不知道这个符号在哪里，其 具体的地址是什么。需要在连接的过程中，把对这些外部符号的引用重新定位到其 真正定义的位置上，所以称目标文件为'可重定位'或者'待重定位'的。
共享目标文件 (shared object file) ，即动态连接库文件。它在以下两种情况下 被使用：第一，在连接过程中与其它动态链接库或可重定位文件一起构建新的目标 文件；第二，在可执行文件被加载的过程中，被动态链接到新的进程中，成为运行 代码的一部分。
可执行文件 (executable file) ，经过连接的，可以执行的程序文件。
目标文件是由汇编器 (assembler) 和连接编辑器 (link editor) 生成的，内容是二进 制，而非可读的文本形式，是可以直接在处理器上运行的代码。
在本章接下来的内容里，主要讨论 ELF 文件的格式和它如何用于构建一个程 序。
----------------------------------------------------------------------------------------------------

[#2] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=13
     text_len=575 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 13, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "e_ident"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
e_ident
最开始处的这 16 个字节含有 ELF 文件的识别标志，并且提供了一些用于解码 和解析文件内容的数据，是不依赖于具体操作系统的。
在前面提到过， ELF 格式提供的目标文件框架可以支持多种处理器，以及多 种编码方式。针对不同的体系结构和编码格式， ELF 文件的内容是会截然不同的。 如果不知道编码格式，系统将无法知道怎么去读取目标文件；如果系统结构与本机 不同，也将无法解析和运行。这些信息需要以独立的格式存放在一个默认的地方， 所有系统都约定好从文件的同一个地方来读取这些信息，这就是 ELF 标识的作 用。
ELF 文件最开始的这一部分的格式是固定并通用的，在所有平台上都一样。 所有处理器都可能用固定的格式去读取这一部分的内容，从而获知这个 ELF 文件 中接下来的内容应该如何读取和解析。
ELF 标识，即前述 ELF 文件头结构最开始的 16 个字节，作为一个数组，它的 各个索引位置的字节数据有固定的含义。
图 1-4 e_ident[] 数组各个索引位置的含义
在上述各索引位置中将存放的数据如下：
EI_MAG0 ~ EI_MAG3
文件的最前面 4 字节 e_ident[EI_MAG0] ~ e_ident[EI_MAG3] 的内容被称为 '魔数'，用于标识这是一个 ELF 文件。这四个字节存放的内容是固定的：
----------------------------------------------------------------------------------------------------

[#3] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=9
     text_len=44 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 9, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "ELF 文件头 (ELF header)"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
ELF 文件头 (ELF header)
位于文件的最开始处，包含有整个文件的结构信息。
----------------------------------------------------------------------------------------------------

[#4] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=78
     text_len=81 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 78, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "3.1 ELF 文件头"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
3.1 ELF 文件头
本节以 part.o 为例，演示 ELF 文件头。
使用以下命令可以打印出 ELF 文件的结构信息，全部输出内容请见附录部分图 B-2 。
----------------------------------------------------------------------------------------------------

[#5] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=1
     text_len=34 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 1, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
ELF 格式解析
--基于 ELF 规范 v1.2 版本
赵 凤 阳
----------------------------------------------------------------------------------------------------

[#6] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=79
     text_len=147 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 79, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "[10 ~ 11]"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
[10 ~ 11]
e_type ，即 ELF 文件的种类。这里要注意一下， e_type 为 Elf_32_Half 类 型，占两字节，虽然字节表示为 '0100' ，但因为本文件是 LSB 编码，即低字节在 前，所以逻辑上实际的值为 '0001' ，即 'ET_REL' ，是可重定位文件。
----------------------------------------------------------------------------------------------------

[#7] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=5
     text_len=2 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 5, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "前言"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
前言
----------------------------------------------------------------------------------------------------

[#8] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=7
     text_len=1181 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 7, "file_type": "pdf", "content_type": "table", "section_path": ["ELF 格式解析", "名词对照表"], "table_index": 3, "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
[表格摘要] 可执行可连接格式 | : | ELF — ELF 文件头 | ： | ELF header

| 可执行可连接格式   | :   | ELF                     |
|------------|-----|-------------------------|
| ELF 文件头    | ：   | ELF header              |
| 基地址        | ：   | base address            |
| 动态连接器      | ：   | dynamic linker          |
| 动态连接       | ：   | dynamic linking         |
| 全局偏移量表     | ：   | global offset table     |
| 哈希表        | ：   | hash table              |
| 初始化函数      | ：   | initialization function |
| 连接编辑器      | ：   | link editor             |
| 目标文件       | ：   | object file             |
| 函数连接表      | ：   | procedure linkage table |
| 程序头        | ：   | program header          |
| 程序头表       | ：   | program header table    |
| 程序解析器      | ：   | program interpreter     |
| 重定位        | ：   | relocation              |
| 共享目标       | ：   | shared object           |
| 节          | ：   | section                 |
| 节头         | ：   | section header          |
| 节头表        | ：   | section header table    |
| 段          | ：   | segment                 |
| 字符串表       | ：   | string table            |
| 符号表        | ：   | symbol table            |
| 终止函数       | ：   | termination function    |
----------------------------------------------------------------------------------------------------

[#9] score=0.500000  source=产品文档/程序员自我修养.pdf  page=92
     text_len=17 chars
     metadata={"source": "产品文档/程序员自我修养.pdf", "page": 92, "file_type": "pdf", "content_type": "text", "section_path": ["程序员的自我修养", "清单 3-2 查看 ELF 文件头"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
清单 3-2 查看 ELF 文件头
----------------------------------------------------------------------------------------------------

[#10] score=0.500000  source=技术文档/Understanding ELF (ELF格式解析).pdf  page=2
     text_len=3 chars
     metadata={"source": "技术文档/Understanding ELF (ELF格式解析).pdf", "page": 2, "file_type": "pdf", "content_type": "text", "section_path": ["ELF 格式解析", "目 录"], "pre_chunked": true, "rerank_score": 0.5}
----------------------------------------------------------------------------------------------------
目 录
----------------------------------------------------------------------------------------------------
====================================================================================================
FINAL PROMPT  (length=3796 chars)
====================================================================================================
你是一名专业的企业知识助手。请严格基于下方提供的『参考资料』回答用户问题，做到：
1. 答案准确、简洁，必要时分点；
2. 若参考资料不足以回答，请直接说明『资料中未找到相关信息』，不要编造；
3. 在每个引用事实后用 [编号] 标注来源，与参考资料一一对应。

参考资料:
[1] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 8)
1.1 介绍
本章描述 ELF 文件的格式。 ELF ，即 Executable and Linking Format ，译为'可 执行可连接格式'，具有这种格式的文件称为 ELF 文件。
ELF 规范中把 ELF 文件宽泛地称为'目标文件 (object file) '，这与我们平时的 理解不同。一般地，我们把经过编译但没有连接的文件 ( 比如 Unix/Linux 上的 .o 文 件 ) 称为目标文件，而 ELF 文件仅指连接好的可执行文件；在 ELF 规范中，所有符 合 ELF 格式规范的都称为 ELF 文件，也称为目标文件，这两个名字是相同的，而 经过编译但没有连接的文件则称为'可重定位文件 (relocatable file) '或'待重定位 文件 (relocatable file) '。本文采用与此规范相同的命名方式，所以当提到可重定位 文件时，一般可以理解为惯常所说的目标文件；而提到目标文件时，即指各种类型 的 ELF 文件。
目标文件 /ELF 文件主要分为以下三种类型：
可重定位文件 (relocatable file) ，用于与其它目标文件进行连接以构建可执行 文件或动态链接库。可重定位文件就是常说的目标文件，由源文件编译而成，但还 没有连接成可执行文件。在 UNIX 系统下，一般有扩展名 '.o' 。之所以称其为'可 重定位'，是因为在这些文件中，如果引用到其它目标文件或库文件中定义的符号 （变量或者函数）的话，只是给出一个名字，这里还并不知道这个符号在哪里，其 具体的地址是什么。需要在连接的过程中，把对这些外部符号的引用重新定位到其 真正定义的位置上，所以称目标文件为'可重定位'或者'待重定位'的。
共享目标文件 (shared object file) ，即动态连接库文件。它在以下两种情况下 被使用：第一，在连接过程中与其它动态链接库或可重定位文件一起构建新的目标 文件；第二，在可执行文件被加载的过程中，被动态链接到新的进程中，成为运行 代码的一部分。
可执行文件 (executable file) ，经过连接的，可以执行的程序文件。
目标文件是由汇编器 (assembler) 和连接编辑器 (link editor) 生成的，内容是二进 制，而非可读的文本形式，是可以直接在处理器上运行的代码。
在本章接下来的内容里，主要讨论 ELF 文件的格式和它如何用于构建一个程 序。

[2] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 13)
e_ident
最开始处的这 16 个字节含有 ELF 文件的识别标志，并且提供了一些用于解码 和解析文件内容的数据，是不依赖于具体操作系统的。
在前面提到过， ELF 格式提供的目标文件框架可以支持多种处理器，以及多 种编码方式。针对不同的体系结构和编码格式， ELF 文件的内容是会截然不同的。 如果不知道编码格式，系统将无法知道怎么去读取目标文件；如果系统结构与本机 不同，也将无法解析和运行。这些信息需要以独立的格式存放在一个默认的地方， 所有系统都约定好从文件的同一个地方来读取这些信息，这就是 ELF 标识的作 用。
ELF 文件最开始的这一部分的格式是固定并通用的，在所有平台上都一样。 所有处理器都可能用固定的格式去读取这一部分的内容，从而获知这个 ELF 文件 中接下来的内容应该如何读取和解析。
ELF 标识，即前述 ELF 文件头结构最开始的 16 个字节，作为一个数组，它的 各个索引位置的字节数据有固定的含义。
图 1-4 e_ident[] 数组各个索引位置的含义
在上述各索引位置中将存放的数据如下：
EI_MAG0 ~ EI_MAG3
文件的最前面 4 字节 e_ident[EI_MAG0] ~ e_ident[EI_MAG3] 的内容被称为 '魔数'，用于标识这是一个 ELF 文件。这四个字节存放的内容是固定的：

[3] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 9)
ELF 文件头 (ELF header)
位于文件的最开始处，包含有整个文件的结构信息。

[4] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 78)
3.1 ELF 文件头
本节以 part.o 为例，演示 ELF 文件头。
使用以下命令可以打印出 ELF 文件的结构信息，全部输出内容请见附录部分图 B-2 。

[5] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 1)
ELF 格式解析
--基于 ELF 规范 v1.2 版本
赵 凤 阳

[6] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 79)
[10 ~ 11]
e_type ，即 ELF 文件的种类。这里要注意一下， e_type 为 Elf_32_Half 类 型，占两字节，虽然字节表示为 '0100' ，但因为本文件是 LSB 编码，即低字节在 前，所以逻辑上实际的值为 '0001' ，即 'ET_REL' ，是可重定位文件。

[7] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 5)
前言

[8] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 7)
[表格摘要] 可执行可连接格式 | : | ELF — ELF 文件头 | ： | ELF header

| 可执行可连接格式   | :   | ELF                     |
|------------|-----|-------------------------|
| ELF 文件头    | ：   | ELF header              |
| 基地址        | ：   | base address            |
| 动态连接器      | ：   | dynamic linker          |
| 动态连接       | ：   | dynamic linking         |
| 全局偏移量表     | ：   | global offset table     |
| 哈希表        | ：   | hash table              |
| 初始化函数      | ：   | initialization function |
| 连接编辑器      | ：   | link editor             |
| 目标文件       | ：   | object file             |
| 函数连接表      | ：   | procedure linkage table |
| 程序头        | ：   | program header          |
| 程序头表       | ：   | program header table    |
| 程序解析器      | ：   | program interpreter     |
| 重定位        | ：   | relocation              |
| 共享目标       | ：   | shared object           |
| 节          | ：   | section                 |
| 节头         | ：   | section header          |
| 节头表        | ：   | section header table    |
| 段          | ：   | segment                 |
| 字符串表       | ：   | string table            |
| 符号表        | ：   | symbol table            |
| 终止函数       | ：   | termination function    |

[9] 来源: 产品文档/程序员自我修养.pdf (页码: 92)
清单 3-2 查看 ELF 文件头

[10] 来源: 技术文档/Understanding ELF (ELF格式解析).pdf (页码: 2)
目 录

用户问题: ELF 文件是什么？

回答:
====================================================================================================
[diagnose] 10/10 个 chunk 进入 prompt，used=3617/12000
====================================================================================================
LLM RESPONSE
====================================================================================================


ELF 文件是遵循 **Executable and Linking Format（可执行可链接格式）** 规范的文件，用于存储程序的编译和连接信息。它主要分为三种类型：  
1. **可重定位文件**（如 `.o` 文件）：由源文件编译生成，但未连接，需与其他目标文件或库连接后才能成为可执行文件或动态库 [1]。  
2. **共享目标文件**（动态链接库）：用于连接阶段或程序运行时动态加载 [1]。  
3. **可执行文件**：已连接完成，可直接运行的程序文件 [1]。  

ELF 文件由汇编器和连接编辑器生成，内容为二进制格式，包含处理器可执行的代码及元数据 [1]。其文件头（ELF header）位于文件起始位置，提供文件结构的基础信息 [3]。
====================================================================================================
response_len=335 chars  ends_with_period=True
```

如上所示，直接从命令行查询检索问题，验证返回的 10 条 Top-N 重排序文本。每条重排文本带有打分的分值、元数据信息和原生文本 chunk。

#### 5.6.2 在线检索方式 2️⃣：Web 页面流式输出

python 命令行直接检索查询无需启动 Web 服务，而通过 Web 页面检索时，**必须启动如下 Web 服务**：

> 💥 注意：运行此命令的终端不能关闭，需保持运行。RAGAS 的检索评估进度在此终端返回。

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python main.py web --port 8881

Collecting usage statistics. To deactivate, set browser.gatherUsageStats to false.

2026-11-26 23:40:48.716 Uvicorn server started on :::8881

  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8881
  Network URL: http://192.168.110.10:8881    # 使用此地址从浏览器访问 Web 页面
  External URL: http://124.79.216.202:8881
...
Initialized Milvus collection: documents (技术文档) with BM25 sparse
Initialized Milvus collection: projects (项目案例) with BM25 sparse
Initialized Milvus collection: questions (常见疑难) with BM25 sparse
Agentic RAG Pipeline initialized (Provider: siliconflow)
Initialized Milvus collection: documents (技术文档) with BM25 sparse
Initialized Milvus collection: projects (项目案例) with BM25 sparse
Initialized Milvus collection: questions (常见疑难) with BM25 sparse
...
Evaluating:   0%|                                                                                                                                  | 0/3 [00:00<?, ?it/s]Exception raised in Job[1]: BadRequestError(Error code: 400 - {'code': 20081, 'message': 'n must be 1', 'data': None})
No statements were generated from the answer.
Evaluating:  67%|█████████████████████████████████████████████████████████████████████████████████▎                                        | 2/3 [00:05<00:02,  2.52s/it]
...
[retrieve] collections=['documents'], candidates=20, time_ms=126
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
Batch rerank failed: RetryError[<Future at 0x7f52114f0140 state=finished raised HTTPError>], fallback to default scores.
[rerank] candidates=20, top_n=10, time_ms=3082
...
[retrieve] collections=['documents'], candidates=20, time_ms=5453
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
Batch rerank failed: RetryError[<Future at 0x7f5051088680 state=finished raised HTTPError>], fallback to default scores.
[rerank] candidates=20, top_n=10, time_ms=3075
Evaluating: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [01:46<00:00, 35.65s/it]
Exception raised in Job[2]: AttributeError('NoneType' object has no attribute 'generate')
Evaluating: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [01:01<00:00, 20.40s/it]
...
Evaluating:   0%|                                                                                                                                  | 0/3 [00:00<?, ?it/s]Exception raised in Job[1]: BadRequestError(Error code: 400 - {'code': 20081, 'message': 'n must be 1', 'data': None})
Evaluating: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [01:14<00:00, 24.94s/it]
...
```

```plaintext
...
RetryError: RetryError[<Future at 0x70a65feae810 state=finished raised HTTPError>]
Exception raised in Job[0]: TimeoutError()
Evaluating: 100%|████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [03:00<00:00, 60.00s/it]
...
API request failed: HTTPSConnectionPool(host='api.siliconflow.cn', port=443): Read timed out. (read timeout=60)
[retrieve] collections=['documents'], candidates=18, time_ms=62134
API request failed: HTTPSConnectionPool(host='api.siliconflow.cn', port=443): Read timed out. (read timeout=60)
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 400 Client Error: Bad Request for url: https://api.siliconflow.cn/v1/chat/completions
Batch rerank failed: RetryError[<Future at 0x70a66c4545f0 state=finished raised HTTPError>], fallback to default scores.
[rerank] candidates=18, top_n=10, time_ms=63161
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
API request failed: 429 Client Error: Too Many Requests for url: https://api.siliconflow.cn/v1/chat/completions
...
```

启动浏览器，输入命令行中返回的地址。首次打开 Web 页面时将 **等待数秒钟**，原因在于 Web 服务需确认与 Milvus 向量数据库以及生成模型的连接状态：

![rag-web-test-1](images/rag-web-test-1.png)

![rag-web-test-2](images/rag-web-test-2.png)

🎉🎉🎉 **<font color="green">至此，Agentic RAG 应用已部署完成，可执行内部知识库查询！</font>**

## <img src="images/emoji/sqlite.png" style="width:2%"> 6. Agentic RAG 应用调试：SQLite3 数据库中获取日志数据（仅用于调试与排错）

RAG 应用运行过程中，本项目内会生成三个 SQLite3 日志库：

- [x] **logs/index_log.db**：索引事件
- [x] **logs/queries.db**：查询记录+RAGAS
- [x] **logs/debug_queries.db**：调试记录（结构与 queries.db 相同）

**SQLite3 相关命令**：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ sudo dnf install -y sqlite    # 安装 SQLite3 命令行工具
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ sqlite3 logs/index_log.db     # 进入交互模式
SQLite version 3.34.1 2021-01-20 14:10:07
Enter ".help" for usage hints.
sqlite> .tables    # 列出所有表
index_events  index_jobs
sqlite> .schema index_events    # 查看表结构
CREATE TABLE index_events (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    job_id TEXT NOT NULL,
                    event_type TEXT NOT NULL,            -- job_start / file_start / file_done / file_error / job_end / job_error
                    file_path TEXT,
                    message TEXT,
                    created_at TEXT NOT NULL
                );
CREATE INDEX idx_index_events_job ON index_events(job_id);
sqlite> .quit
```

**导出查询 CSV**：

> 说明：此功能常用于后期维护和调试中，CSV 文件导出后可以表格形式查看。

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/export_queries.py --days 7 --output queries_export.csv
# 导出最近 7 天记录到 CSV

(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/export_queries.py --output all_queries.csv
# 导出全部记录

(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ sqlite3 -csv -header logs/queries.db "SELECT * FROM queries;" > /tmp/q.csv
# 原生 SQLite3 导出查询记录
```

时间字段统一是 UTC ISO 格式，转北京时间加 8 小时：datetime(created_at, '+8 hours')。

**logs/index_log.db —— 索引过程**：

```sql
-- 1) 任务总览：每个索引任务的状态/进度
SELECT id, job_id, dir_name, collection, status,
       processed_files || '/' || total_files AS progress,
       started_at,finished_at
       FROM index_jobs ORDER BY id DESC LIMIT 10;                                                                                                    

-- 2) 逐文件耗时（file_start → file_done 自连接，秒级）
SELECT f.file_path AS file,
       ROUND((julianday(d.created_at) - julianday(f.created_at)) * 86400, 1) AS seconds,
       d.message   -- 含 nodes>=doc_count=N，可手算 nodes/秒
       FROM index_events f
       JOIN index_events d ON d.job_id = f.job_id
                           AND d.file_path = f.file_path
                           AND d.event_type = 'file_done'
     WHERE f.event_type = 'file_start'
     ORDER BY f.id DESC LIMIT 20;

-- 3) 失败文件及原因
SELECT file_path, message, datetime(created_at, '+8 hours') AS time
       FROM index_events WHERE event_type = 'file_error'
       ORDER BY id DESC LIMIT 20;

-- 4) 某个任务完整事件流（把 job_id 换成 2) 里查到的）
SELECT event_type, file_path, message, datetime(created_at, '+8 hours') AS time
       FROM index_events WHERE job_id = '替换成job_id'
       ORDER BY id;
```

**配合 shell 实时监控**：

```bash
(.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ watch -n 10 'sqlite3 -column logs/index_log.db "SELECT processed_files, total_files, status FROM index_jobs ORDER BY id DESC LIMIT 3;"'
```

**logs/queries.db —— 查询质量耗时**：

```sql
-- 1) 最近 10 条查询（转本地时间）
SELECT id, datetime(created_at, '+8 hours') AS time,
       substr(query_text, 1, 30) AS query,
       query_type, total_time_ms,
       ragas_faithfulness AS faith
       FROM queries ORDER BY id DESC LIMIT 10;

-- 2) 最慢的 10 条（定位性能问题）
SELECT id, substr(query_text,1,40) AS query,
       retrieval_time_ms, generation_time_ms, total_time_ms
       FROM queries ORDER BY total_time_ms DESC LIMIT 10;

-- 3) 平均耗时 & 平均 RAGAS（按问题类型分组）
SELECT query_type,
       COUNT(*) AS n,
       ROUND(AVG(retrieval_time_ms)) AS avg_retrieval,
       ROUND(AVG(generation_time_ms)) AS avg_generation,
       ROUND(AVG(total_time_ms)) AS avg_total,
       ROUND(AVG(ragas_faithfulness), 3) AS avg_faith
       FROM queries
       WHERE created_at > datetime('now', '-7 days')   -- 只看最近 7 天
       GROUP BY query_type;

-- 4) 用户反馈统计（赞/踩）
SELECT rating, COUNT(*) AS n FROM feedback GROUP BY rating;

-- 5) 被踩的 query 是什么（找 badcase）
SELECT q.id, substr(q.query_text,1,50) AS query, q.ragas_faithfulness, f.comment
       FROM feedback f JOIN queries q ON q.id = f.query_id
       WHERE f.rating = -1 ORDER BY f.id DESC LIMIT 20;
```

查询时加 mode=ro（只读）最稳妥 —— queries.db 每次查询都在异步写 RAGAS 分数，直接 sqlite3 logs/queries.db 打开若遇到 database is locked，换只读 URI 或加 -readonly 参数。

## 📜 7. 附录

### ✔️ 7.1 本项目 RAG 应用交付前优化

- **优化1：在线检索生成时间严重超时**
  - 瓶颈1：RRF 融合结束后进行 rerank，如果融合后的条目越多，那么 rerank 花费较长时间（次要原因）。
  - 瓶颈2：RAGAS 评估整合在 web/app.py 中导致评估过程阻塞检索生成流程，最终造成整体查询时间远大于 120000ms (4分钟多)，用户体验很差。将 RAGAS 评估放在后台 **异步执行**，Web 持续显示 SQLite3 数据库中的统计数据（主要原因）。
- **优化2：Web 侧边栏与对话框显示**
  - Logo 显示：添加顶部动态 Logo
  - 检索范围：手动添加检索范围选择框，提高检索生成准确率，依然保留自动选择功能。
  - 独立索引：手动指定多个 collection 索引文件数量，避免大量文件同时索引而造成 Milvus 高负载与 token 大量消耗。
  - 查询统计：添加从用户查询到结果返回消耗的总时长
  - RAGAS 评估：添加 RAG 系统评估指标
- **优化3：索引状态显示调整**
  - 多个 collections 索引中断问题：解决多个 collection 同时索引时，一个索引中断另一个索引的问题。
  - 始终显示索引状态：当刷新页面，索引进度立即消失，也无法显示索引完成度。采用多线程模型，将索引放置后台执行，索引状态也不放在 Web 内存中，而是直接从 SQLite3 数据库中再次读取显示在页面上。
- **优化4：Docling 有效处理 PDF 文件**
  - 表格处理优化：表头+首行，表格内容 Markdown，一并拼成 text，供 BM25 检索使用。
  - OCR 功能启用：OCR 格式文件处理，失败回退 PyMuPDF。
    - HuggingFace 模型下载
    - rapidocr 模块依赖模型下载
    - 项目代码要有实现

  > 注意：原始实现中未启用稀疏索引和表格的索引，丢失表格有效信息，也未启用 OCR 扫描件识别！

- **优化5：DOCX/PPTX/HTML 处理**
  - 多文件格式处理：.doc 格式文件多半不兼容 Docling，因此保留 python3-doc 模块处理。
- **优化6：CSS 改写美化 Web 页面**
  - _theme.py 调整：新增 theme 程序调整前端 Streamlit 页面
- **优化7：最终返回回答优化**
  - 提高 top_n_rerank 数量
  - 提高塞进 prompt 的最大 token 数量
  - 提高生成模型的 token 数量

  > 注意：表格数据或跨多文件检索的结果可能需要更多的 chunk 才能准确的返回！

### 📸 7.2 OCR 快速判断 PDF 文件页面类型

判断 PDF 是不是 "扫描件/需要 OCR"，本质上是 **判断它每页有没有可提取的文本层**。当前项目里已经有现成的依赖（docling / PyMuPDF），下面给两种方式，从最轻量到最贴近工程实践。

推荐，最快：**用 PyMuPDF 直接看文本层**

- unified_loader.py 已经引入 PyMuPDF 做回退，直接借用它的 page.get_text()：如果多页文本长度都接近 0，但页面有图，就是扫描/OCR PDF。
- 用法：

  ```bash
  # 单文件
  (.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/detect_pdf_ocr.py 常见疑难/202604-1386829.pdf

  # 整个目录（递归）
  (.rag-runtime) [runner@agentic-rag agentic-mixed-rag]$ python scripts/detect_pdf_ocr.py 技术文档
  kind       need_ocr pages  empty%   img%  file
  text          False     7    0.0%   0.0%  技术文档/MDS - Microarchitectural Data Sampling - CVE-2018-12130, CVE-2018-12126, CVE-2018-12127, and CVE-2019-11091.pdf
  mixed          True    23   13.0%  43.5%  技术文档/Non-uniform memory access (NUMA).pdf
  text          False    37    0.0%   0.0%  技术文档/Tutorial - Perf Wiki.pdf
  mixed          True   108    0.0%   6.5%  技术文档/Understanding ELF (ELF格式解析).pdf
  mixed          True   142   10.6%  40.8%  技术文档/Velocity2015-Linux Performance Tools.pdf
  mixed          True   108    0.0%   1.9%  技术文档/red_hat_developer_toolset-7-user_guide-en-us.pdf
  mixed          True    55    0.0%   3.6%  技术文档/red_hat_enterprise_linux-7-resource_management_guide-zh-cn.pdf
  mixed          True    94    0.0%   3.2%  技术文档/red_hat_enterprise_linux-7-systemtap_beginners_guide-en-us.pdf
  mixed          True   282    0.0%   8.5%  技术文档/red_hat_enterprise_linux-8-monitoring_and_managing_system_status_and_performance-en-us.pdf
  ```

  1️⃣ text：不需要 OCR，Docling 可以关掉 ocr_enabled 加速；</br>
  2️⃣ scanned / scanned_no_image：必须开 OCR 才能提取内容；</br>
  3️⃣ mixed：建议开 OCR（Docling 会自动只对无文本层的页跑 OCR）

- 判定阈值调整建议：
  - TEXT_MIN_CHARS=20：中文扫描件有时会残留几个乱码字符，20 比较稳；PDF 里全是英文数字表格的话可以放到 5。
  - IMAGE_RATIO=0.6：越大越严格（越难被判为扫描件）。对 "每页头都有 logo 图但正文是文字" 的模板类 PDF，用 0.6~0.7 比较合适。

### 📈 7.3 RAG 效果评估

#### 7.3.1 检索环节评估

| 指标 | 含义 |
| ----- | ----- |
| **召回率 Recall@K** | 检索到的相关文档数 / 实际相关文档数 |
| **平均倒排率 MRR** | 相关文档的平均排名倒数 |
| **NDCG（归一化折损累积增益）**| 综合考虑文档相关性与排序位置 |
| **Precision@K** | 前 K 条结果中相关文档比例 |
| **Coverage / Diversity** | 检索结果的主题多样性 |

✅ 优秀的 RAG 模型在 Recall@K 和 MRR 上表现较高，同时保持检索结果的多样性。

#### 7.3.2 生成环节评估

| 指标 | 含义 |
| ----- | ----- |
| **Rouge-L / BLEU** | 文本与参考答案的 n-gram 重叠度 |
| **BERTScore / Embedding Similarity** | 基于语义向量的文本相似度 |
| **Factuality** | 检查生成内容是否符合检索事实 |
| **Diversity** | 语言自然度与生成多样性 |
| **Hallucination Rate** | 模型幻觉（编造信息）的比例 |

## 📚 8. 参考链接

- [Kimi Code](https://www.kimi.com/code?from=kfc_overview_topbar)
- [LlamaIndex](https://www.llamaindex.ai/)
- [LlamaIndex Framework](https://developers.llamaindex.ai/python/framework/)
- [Introduction to RAG](https://developers.llamaindex.ai/python/framework/understanding/rag/)
- [Docling Docs](https://docling-project.github.io/docling/)
- [Milvus Docs](https://milvus.io/docs/zh)
- [milvusdb/milvus | DockerHub](https://hub.docker.com/r/milvusdb/milvus)
- [容器化部署 Milvus 向量数据库：从开发到生产环境的完整指南 | 博客园](https://www.cnblogs.com/ycfenxi/p/19926766)
- [从0搭一套RAG系统，我踩的6个坑](https://mp.weixin.qq.com/s/AEtzeI-QrgHFjKWD1SZWGQ)
