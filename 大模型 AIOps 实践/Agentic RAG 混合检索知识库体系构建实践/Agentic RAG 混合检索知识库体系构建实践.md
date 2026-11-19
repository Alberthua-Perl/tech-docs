# <img src="images/emoji/llama-logo.jpg" style="width:2%"> Agentic RAG 混合检索知识库体系构建实践

## 文档说明

本文档作为企业内部自建 RAG 知识库问答查询系统的实施参考。

## 文档目录

- [ Agentic RAG 混合检索知识库体系构建实践](#-agentic-rag-混合检索知识库体系构建实践)
  - [文档说明](#文档说明)
  - [文档目录](#文档目录)
  - [🏷️ 1. 部署环境说明与版本](#️-1-部署环境说明与版本)
  - [🪄 2. RAG 知识库逻辑框架](#-2-rag-知识库逻辑框架)
  - [3. 🎉 RAG 知识库项目结构解析](#3--rag-知识库项目结构解析)
  - [ 4. Rocky Linux 9.8 安装部署](#-4-rocky-linux-98-安装部署)
  - [ 5. Docker Compose 容器引擎实施](#-5-docker-compose-容器引擎实施)
  - [ 6. Milvus 向量数据库多容器部署实践](#-6-milvus-向量数据库多容器部署实践)
    - [6.1 Milvus 数据库架构与数据写入流程](#61-milvus-数据库架构与数据写入流程)
    - [6.1 Standalone 模式：Docker 单容器运行](#61-standalone-模式docker-单容器运行)
    - [6.2 多容器模式：Docker Compose 运行](#62-多容器模式docker-compose-运行)
    - [6.3 Python SDK 连接测试 Milvus](#63-python-sdk-连接测试-milvus)
  - [🎨 7. 使用 zilliz/attu 客户端连接 Milvus 向量数据库](#-7-使用-zillizattu-客户端连接-milvus-向量数据库)
  - [ 8. Python 开发环境与依赖包设置](#-8-python-开发环境与依赖包设置)
  - [ 9. Docling 组件准备](#-9-docling-组件准备)
    - [9.1 ~/.cache/huggingface/hub/ 中的 Docling 模型](#91-cachehuggingfacehub-中的-docling-模型)
    - [9.2 rapidocr\_onnxruntime 自带的 OCR 模型](#92-rapidocr_onnxruntime-自带的-ocr-模型)
    - [9.3 Docling 各模型的功能分工](#93-docling-各模型的功能分工)
  - [🧩 10. RAG 分块策略汇总](#-10-rag-分块策略汇总)
  - [11. python 命令行文件入库](#11-python-命令行文件入库)
  - [📤 12. RAG 知识库构建：索引多类型格式文件](#-12-rag-知识库构建索引多类型格式文件)
  - [🥏 13. RAG 知识库检索：在线检索测试](#-13-rag-知识库检索在线检索测试)
  - [📈 14. RAG 效果评估](#-14-rag-效果评估)
    - [14.1 检索环节评估](#141-检索环节评估)
    - [14.2 生成环节评估](#142-生成环节评估)
    - [14.3 RAG 幻觉问题与应对](#143-rag-幻觉问题与应对)
    - [14.4 RAG 优化与评估的一体化思路](#144-rag-优化与评估的一体化思路)
  - [RAG 系统功能调试](#rag-系统功能调试)
    - [OCR 格式的 PDF 文件判断](#ocr-格式的-pdf-文件判断)
    - [调试 rerank 与  prompt 构建返回](#调试-rerank-与--prompt-构建返回)
    - [获取 SQLite3 数据库的查询与性能数据](#获取-sqlite3-数据库的查询与性能数据)
  - [📜 附录：RAG 项目优化过程](#-附录rag-项目优化过程)
  - [📚 参考链接](#-参考链接)

## 🏷️ 1. 部署环境说明与版本

| 主机名 | 系统角色 | 操作系统 | CPU 数量 | 内存容量 | 存储规划 | IPv4 | Docker | Docker Compose | Milvus |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| agentic-rag.lab.example.com | **RAG** | Rocky Linux 9.8 | 8 | 16G | 250GB 根磁盘 | 192.168.110.X | 29.5.0 | v5.1.3 | v2.6.16 |
| db-vector.lab.example.com | **Milvus** | Rocky Linux 9.8 | 16 | 32G | 250GB 根磁盘 <br> 300G 数据盘 | 192.168.110.Y |29.5.0 | v5.1.3 | v2.6.16 |

💥 注意：

- 以上表格中的参数请根据实际场景进行更改。
- Milvus 向量数据库至少需要 **8G** 可用内存才能运行，低于此内存 milvus-standlone 容器启动失败！

## 🪄 2. RAG 知识库逻辑框架

本项目采用 RAG 在线查询 **混合检索分离** 的方式：

1️⃣ 构建索引阶段：`文档入库 → 分块 → 向量化 + metadata` <br>
2️⃣ 在线查询 **混合检索** 阶段：`用户查询 → 稠密 + 稀疏混合检索 → Rerank → 截断 → Prompt 组装 → 生成 → 引文溯源 / 合规校验`

![rag-hybrid-retrieval-separation-query-arch](images/rag-hybrid-retrieval-separation-query-arch.png)

## 3. 🎉 RAG 知识库项目结构解析

## <img src="images/emoji/rocky.png" style="width:2%"> 4. Rocky Linux 9.8 安装部署

此 RAG 知识库系统部署运行于 Rocky Linux 9.8 操作系统上，因此请预先参考《Rocky Linux 9.8 安装部署交付》文档，根据 `1. 部署环境说明与版本` 的要求安装系统节点用于后续操作。

## <img src="images/emoji/docker-compose.png" style="width:2%"> 5. Docker Compose 容器引擎实施



## <img src="images/emoji/milvus.png" style="width:8%"> 6. Milvus 向量数据库多容器部署实践

### 6.1 Milvus 数据库架构与数据写入流程

### 6.1 Standalone 模式：Docker 单容器运行

以 `Milvus Standalone` 模式部署数据库，但采用 [官方脚本](https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh) 无法正确启动 Milvus 数据库，需更改以下内容修复：

<img src="images/standalone_milvus_bugfix.png" width=80%>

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

### 6.2 多容器模式：Docker Compose 运行

```bash
$ sudo mkdir -p /opt/milvus/volumes
# 创建 Milvus 数据库挂载目录
$ sudo chmod -R 0777 /opt/milvus/volumes
$ sudo cd /opt/milvus/
$ sudo vim milvus-standalone-docker-compose.yml
# 编辑 Milvus 的 docker-compose 文件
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

启动 Milvus 数据库：

```bash
$ sudo docker compose -f ./milvus-standalone-docker-compose.yml up -d
WARN[0000] /home/godev/backup/milvus/milvus-standalone-docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion 
WARN[0000] a network with name milvus exists but was not created for project "milvus".
Set `external: true` to use an existing network 
[+] up 3/3
 ✔ Container milvus-minio-0      Started      0.4s
 ✔ Container milvus-etcd-0       Started      0.4s
 ✔ Container milvus-standalone-0 Started      0.2s

 $ sudo docker ps
 CONTAINER ID   IMAGE                                      COMMAND                  CREATED      STATUS                 PORTS                                                                                          NAMES
bd7a6410b440   milvusdb/milvus:v2.6.16                    "/tini -- milvus run…"   2 days ago   Up 4 hours (healthy)   0.0.0.0:9091->9091/tcp, [::]:9091->9091/tcp, 0.0.0.0:19530->19530/tcp, [::]:19530->19530/tcp   milvus-standalone-0
b72bdcdbff9c   quay.io/coreos/etcd:v3.5.25                "etcd -advertise-cli…"   2 days ago   Up 4 hours (healthy)   2379-2380/tcp                                                                                  milvus-etcd-0
b5c830a39edc   minio/minio:RELEASE.2024-12-18T13-15-44Z   "/usr/bin/docker-ent…"   2 days ago   Up 4 hours (healthy)   0.0.0.0:9000-9001->9000-9001/tcp, [::]:9000-9001->9000-9001/tcp                                milvus-minio-0
# 查看 Milvus 数据库各组件容器运行状态
```

### 6.3 Python SDK 连接测试 Milvus

```python
from pymilvus import MilvusClient

client = MilvusClient(uri="http://localhost:19530", db_name="default")
print(client.list_collections())
```

## 🎨 7. 使用 zilliz/attu 客户端连接 Milvus 向量数据库

## <img src="images/emoji/python.png" style="width:2%"> 8. Python 开发环境与依赖包设置

## <img src="images/emoji/duck.png"  style="width:2%"> 9. Docling 组件准备

为了让 Docling 能有效识别 PDF 版面组织、表格化结构以及 OCR 扫描格式，需要准备以下相关模型与模块：

### 9.1 ~/.cache/huggingface/hub/ 中的 Docling 模型

- `models--docling-project--docling-layout-heron`：版面检测模型
- `models--docling-project--docling-models`：TableFormer 等结构识别模型

这些模型不随 pip install docling 一起装进来，而是首次调用 DocumentConverter 时通过 huggingface_hub 从 HF 上按需下载，或者用 docling 自带的 CLI 一次性预拉取到 HF 的标准缓存目录（$HF_HOME/hub，默认就是 ~/.cache/huggingface/hub/）。两种做法：

1️⃣ **方式 A — 预下载（推荐，离线/生产环境）**：

```bash
$ source .rag-runtime/bin/activate
$ pip install "docling>=1.0.0"    # 已在 requirements.txt
# 或： pip install docling-tools
$ docling-tools models download   # 拉全部默认模型
# 只拉需要的几个：
$ docling-tools models download layout tableformer    # 推荐用法
```

2️⃣ **方式 B — 首次运行时自动下载**：

只要 pip install docling 装好，并且机器能访问 huggingface.co（或设置了镜像 HF_ENDPOINT=https://hf-mirror.com），第一次跑 DocumentConverter().convert(pdf) 时 docling 会自己把上面那两个 repo snapshot_download 下来，结果就在目录结构 models--<org>--<repo>/snapshots/<commit>/… 中。

指定缓存位置可以设 HF_HOME 或 HF_HUB_CACHE；离线运行时设 HF_HUB_OFFLINE=1。

### 9.2 rapidocr_onnxruntime 自带的 OCR 模型

RapidOCR 的检测/方向分类/识别三个 ONNX 模型是直接打包在 wheel 里的，不需要额外从网上下载：

```bash
$ pip install "onnxruntime>=1.16.0"           # ONNX 运行时后端
$ pip install "rapidocr_onnxruntime>=1.4.0"   # OCR 本体，模型跟随一起装
```

装完模型文件位于 site-packages/rapidocr_onnxruntime/models/（det/cls/rec 三个 .onnx），Docling 探测到 rapidocr_onnxruntime 可 import 就会启用它，全程离线可用。GPU 加速可换成 onnxruntime-gpu。

### 9.3 Docling 各模型的功能分工

Docling 的 PDF 处理是三层流水线，各干各的：

| 层 | 模型 | 位置 | 作用 |
| ----- | ----- | ----- | ----- |
| 1️⃣ 版面分析 | docling-layout-heron (164M) | ~/.cache/huggingface/hub/models--docling-project--docling-layout-heron | 在每页图像上画框：识别哪块是 title / section_header / paragraph / table / picture / page_header。这是 "结构感知分块" 和 section_path 之所以能生效的根本原因。 |
| 2️⃣ 表格结构 | docling-models/tableformer (342M) | .../docling-models/snapshots/.../model_artifacts/tableformer/fast/, accurate/ | 拿到 "这块是表格" 的框后，进一步识别表格的行列结构（哪几个单元格属于同一行、跨列合并等），才有 export_to_markdown() 里正确的 markdown 表格。 |
| 3️⃣ 文字识别 | rapidocr PP-OCRv6 (~10M，随包带) | .rag-runtime/lib/.../rapidocr/models/ | 仅在文本抽取失败时（图片型 PDF、扫描件）才被调用，从像素里识别文字。 |

也就是说：

- 文本型 PDF：层 1️⃣+2️⃣ 用到，层 3️⃣ 不用。
- 扫描/图片 PDF：层 1️⃣+2️⃣+3️⃣ 都用。

RapidOCR 只负责第三步 "字变文本"，替代不了前两步。

测试扫描件时输出的这行：Loading weights: 100%|██████████| 770/770 [00:00<00:00, 2697.47it/s]

就是 tableformer 加载权重（770 层）—— 即使那份测试 PDF 没有表格，只要 do_table_structure=True，模型就会被加载做 "这一页里有没有表格" 的检测。RapidOCR 那三个 .onnx 加载在它上面几行，是另外一码事。

能不能省这 500M？

理论上可以，代价明显：

- 删 docling-layout-heron（164M）：Docling 的 StandardPdfPipeline 强依赖 layout 模型；删了会直接报错、fallback 到 PyMuPDF，你就丧失了 "结构感知分块 + section_path + 表格识别"。
- 删 docling-models/tableformer（342M）：如果你把 pipeline_options.do_table_structure = False，可以不加载它。但那样 Docling 不会输出表格结构，你的 "表格双表示" 也就无从谈起。表格 chunk 会变成一段没格式的文字流。
- 删 rapidocr 模型：随包发布，删了下次 pip install rapidocr_onnxruntime 又回来。

建议保留现状。三层加起来约 500M，对比它们提供的能力（结构感知 + 表格结构 + OCR）非常划算。

## 🧩 10. RAG 分块策略汇总

| 分块策略 | 策略描述 | 优点 | 缺点 | 适用场景 |
| ----- | ----- | ----- | ----- | ----- |
| 固定分块 | 按照固定字符数分块，例如每 500 个 token 分一块，相邻块的边界处重叠 100 个 token（冗余设计，缓解语义截断问题）。 | 实现简单，速度快。 | 容易拆断句子，破坏语义完整性。 | 简单的 FAQ 文档，对检索精度要求不高。 |
| 递归分块 | 先按段落分块，如果段落太大，再按句子分块，直到分块大小符合要求。 | 尽量保留段落与层级的语义完整性。 | 对于结构复杂的文档，仍然会有语义截断。 | 有层级结构的文档，例如法律手册、金融报告和技术博客等。是大多数 RAG 项目的首选。 |
| 语义分块 | 通过余弦相似性衡量相邻句子的语义关联性。若相似度高，则合为一块；一旦相似度低于下限，即视为语义边界，分为两块。 | 保证每个分块的语义是一致的，极大提升检索准确性。 | 需要计算语义关联性，成本高。 | 长文和深度内容。 |
| 结构分块 | 按照特定的文档结构分块。例如 Markdown 按照标题层级分块；HTML 按照标签层级分块；PDF 按照页或章节分块；代码按照函数、类或包分块。 | 当文档有清晰的结构时，这种结构本身就是天然的语义边界，这种情况下结构分块是最靠谱的。 | 依赖文档有清晰的结构。 | 有特定结构的文档，例如金融或法律等有清晰章节的文档、代码、Makedown、HTML 等。 |
| 父子分块 | 无论是哪种分块策略，都会遇到一个矛盾：小块检索精准但上下文缺失，大块上下文完整但检索不准。父子分块的解题思路是先把文档分成小块，再把小块关联到它的父级段落（大块）。检索时先命中小块，再把对应的父级段落一起放入 Prompt。 | 结合了小块检索精准和大块上下文完整的优势。 | 增加索引内存和多一次关联查询。 | 长文和深度内容。 |

## 11. python 命令行文件入库

> 注意：Web 页面中也预留了从 Web 端启用或禁用文件入库的方式，但此方式需要管理员用户启用！普通用户在 Web 页面中只进行检索查询。

```bash

```

## 📤 12. RAG 知识库构建：索引多类型格式文件

此 RAG 知识库系统支持常见的多类型格式文件，包括：

## 🥏 13. RAG 知识库检索：在线检索测试

## 📈 14. RAG 效果评估

### 14.1 检索环节评估

| 指标 | 含义 |
| ----- | ----- |
| 召回率 Recall@K | 检索到的相关文档数 / 实际相关文档数 |
| 平均倒排率 MRR | 相关文档的平均排名倒数 |
| NDCG（归一化折损累积增益）| 综合考虑文档相关性与排序位置 |
| Precision@K | 前 K 条结果中相关文档比例 |
| Coverage / Diversity | 检索结果的主题多样性 |

✅ 优秀的 RAG 模型在 Recall@K 和 MRR 上表现较高，同时保持检索结果的多样性。

### 14.2 生成环节评估

| 指标 | 含义 |
| ----- | ----- |
| Rouge-L / BLEU | 文本与参考答案的 n-gram 重叠度 |
| BERTScore / Embedding Similarity | 基于语义向量的文本相似度 |
| Factuality | 检查生成内容是否符合检索事实 |
| Diversity | 语言自然度与生成多样性 |
| Hallucination Rate | 模型幻觉（编造信息）的比例 |

### 14.3 RAG 幻觉问题与应对

🌀 幻觉的来源：

- 检索阶段召回的文档不相关或缺失关键信息
- LLM 忽略检索内容、凭语言模式生成
- 检索文档存在歧义或事实错误
- Prompt 设计不当，边界约束不足。

💡 主要解决方案：

- 增强 Prompt 约束：明确指令 “请仅依据提供的文档回答”
- 引用标注机制：让模型输出时附带来源引用
- Fact-checking 模型：生成后自动事实核查
- Confidence Scoring：模型为自身输出打分，低置信度则再生成。

### 14.4 RAG 优化与评估的一体化思路

优化目标：

- 检索更准：召回覆盖率高、排序准确
- 上下文更稳：文档干净、冗余少
- 生成更真：幻觉率低、语义连贯

评估目标：

- 通过多维指标量化 “召回—生成—事实一致性” 的全链路质量。
- 结合 自动评估 + 人类评估，实现持续闭环优化。

## RAG 系统功能调试

### OCR 格式的 PDF 文件判断

判断 PDF 是不是 "扫描件/需要 OCR"，本质上是判断它每页有没有可提取的文本层。当前项目里已经有现成的依赖（docling / PyMuPDF），下面给两种方式，从最轻量到最贴近工程实践。

推荐，最快：用 PyMuPDF 直接看文本层

- unified_loader.py 已经引入 PyMuPDF 做回退，直接借用它的 page.get_text()：如果多页文本长度都接近 0，但页面有图，就是扫描/OCR PDF。
- 用法：

  ```bash
  # 单文件
  python scripts/detect_pdf_ocr.py 项目方案/202604-1386829.pdf

  # 整个目录（递归）
  python scripts/detect_pdf_ocr.py 产品文档 项目方案 常见疑难

  输出示例（kind 一列就是结论）：

  kind               pages  empty%  img%    chars  file
  text                  42    0.0%   4.8%   85342  产品文档/xxx.pdf
  scanned               18   94.4%  100.0%     37  项目方案/xxx.pdf
  mixed                 60   35.0%   60.0%   12048  产品文档/yyy.pdf
  ```

  1️⃣ text → 不需要 OCR，Docling 可以关掉 ocr_enabled 加速；</br>
  2️⃣ scanned / scanned_no_image → 必须开 OCR 才能提取内容；</br>
  3️⃣ mixed → 建议开 OCR（Docling 会自动只对无文本层的页跑 OCR）

- 判定阈值调整建议：
  - TEXT_MIN_CHARS=20：中文扫描件有时会残留几个乱码字符，20 比较稳；PDF 里全是英文数字表格的话可以放到 5。
  - IMAGE_RATIO=0.6：越大越严格（越难被判为扫描件）。对"每页头都有 logo 图但正文是文字"的模板类 PDF，用 0.6~0.7 比较合适。

### 调试 rerank 与  prompt 构建返回

### 获取 SQLite3 数据库的查询与性能数据

## 📜 附录：RAG 项目优化过程

- **优化1：在线检索生成时间严重超时**
  - 瓶颈1：RRF 融合结束后进行 rerank，如果融合后的条目越多，那么 rerank 花费较长时间（次要原因）。
  - 瓶颈2：RAGAS 评估整合在 web/app.py 中导致评估过程阻塞检索生成流程，最终造成整体查询时间远大于 120000ms (4分钟多)，用户体验很差。将 RAGAS 评估放在后台异步执行，Web 持续显示 SQLite3 数据库中的统计数据（主要原因）。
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
- **优化6：FastAPI 多端点支持（暂未测试）**
  - 跨平台支持：兼容其他组件的 API 调用，需要 API Key 设置。
- **优化7：CSS 改写美化 Web 页面**
  - _theme.py 调整：新增 theme 程序调整前端 Streamlit 页面
- **优化8：最终返回回答优化**
  - 提高 top_n_rerank 数量
  - 提高塞进 prompt 的最大 token 数量
  - 提高生成模型的 token 数量

  > 注意：表格数据或跨多文件检索的结果可能需要更多的 chunk 才能准确的返回！

- 待解决问题：
  - 索引阶段：
    - Docling 处理 PDF 文件的逻辑是什么？
    - 如何使用当前项目中的类或方法对 PDF 文件做分块，返回分块后的结果？
    - 如何从 Milvus 中去除重复索引的文件数据？
    - 如何确认索引的文件对应哪些向量？
  - SQLite3 数据库操作： 
    - 如何对 SQLite3 进行 CRUD（sqlite3 命令行与 Python 程序）？

## 📚 参考链接

- [milvusdb/milvus | DockerHub](https://hub.docker.com/r/milvusdb/milvus)
- [容器化部署 Milvus 向量数据库：从开发到生产环境的完整指南 | 博客园](https://www.cnblogs.com/ycfenxi/p/19926766)
- [从0搭一套RAG系统，我踩的6个坑](https://mp.weixin.qq.com/s/AEtzeI-QrgHFjKWD1SZWGQ)
