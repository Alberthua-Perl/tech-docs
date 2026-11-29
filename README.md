# <img src="emoji/audi-rs-logo.png" style="width:5%"> Linux 修行之道

<center><img src="2027-Audi-RS5-007-1440sw.jpg"></center>

> 以下文档中的内容将根据实际情况进行更新补充！

- [ Linux 修行之道](#-linux-修行之道)
  - [ 1. 机器学习 \& 深度学习](#-1-机器学习--深度学习)
    - [1.1 数学基础](#11-数学基础)
    - [1.2 理论概念 \& 模型基础](#12-理论概念--模型基础)
    - [1.3 Red Hat AI](#13-red-hat-ai)
  - [ 2. AI Infra \& 大模型推理](#-2-ai-infra--大模型推理)
  - [🤖 3. AI 自动化流程（AIOps）](#-3-ai-自动化流程aiops)
    - [3.1 n8n 自动化工作流实战](#31-n8n-自动化工作流实战)
    - [3.2 RAG \& Agent](#32-rag--agent)
  - [ 4. Linux 进阶之路](#-4-linux-进阶之路)
    - [4.1 命令行与工具](#41-命令行与工具)
    - [4.2 系统故障排除](#42-系统故障排除)
    - [4.3 系统性能优化](#43-系统性能优化)
    - [4.4 系统安全加固](#44-系统安全加固)
    - [4.5 磁盘 \& 存储](#45-磁盘--存储)
    - [4.6 网络 \& Web](#46-网络--web)
  - [ 5. Linux 内核原理](#-5-linux-内核原理)
  - [ 6. Linux 服务与配置](#-6-linux-服务与配置)
  - [ 7. Linux 网络虚拟化](#-7-linux-网络虚拟化)
    - [ 7.1 OVN 开放虚拟网络](#-71-ovn-开放虚拟网络)
    - [ 7.2 OpenStack 网络架构](#-72-openstack-网络架构)
  - [ 8. Golang 编程实践](#-8-golang-编程实践)
  - [ 9. 容器技术原理与实践](#-9-容器技术原理与实践)
    - [9.1 概述](#91-概述)
    - [9.2 Docker 容器运行时](#92-docker-容器运行时)
    - [ 9.3 Podman 容器运行时](#-93-podman-容器运行时)
  - [ 10. Kubernetes](#-10-kubernetes)
  - [ 11. Red Hat OpenShift 容器云平台](#-11-red-hat-openshift-容器云平台)
    - [11.1 OpenShift 单节点开发环境部署](#111-openshift-单节点开发环境部署)
    - [11.2 基础架构原理 \& 应用构建发布](#112-基础架构原理--应用构建发布)
  - [ 12. Ceph 分布式存储](#-12-ceph-分布式存储)
  - [ 13. Python 编程实践](#-13-python-编程实践)
  - [ 14. DevOps 技术栈](#-14-devops-技术栈)
    - [ 14.1 【Lab】Jenkins 的 CI/CD 之旅 —— 构建发布容器化 Node.js、Python 与 Java 应用](#-141-labjenkins-的-cicd-之旅--构建发布容器化-nodejspython-与-java-应用)
    - [14.2 简易 CI/CD 平台部署与 Java 应用发布【两种方式】](#142-简易-cicd-平台部署与-java-应用发布两种方式)
  - [ 15. Ansible \& AAP 进阶之路](#-15-ansible--aap-进阶之路)
    - [15.1 社区版本实践](#151-社区版本实践)
    - [15.2 Ansible 自动化进阶实践](#152-ansible-自动化进阶实践)
    - [15.3 Ansible Tower 自动化实践](#153-ansible-tower-自动化实践)

-----

## <img src="emoji/artificial-intelligence-transparent.png" style="width:2%"> 1. 机器学习 & 深度学习

### 1.1 数学基础

- [LaTeX 数学公式编辑常用命令](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/LaTeX%20%E6%95%B0%E5%AD%A6%E5%85%AC%E5%BC%8F%E7%BC%96%E8%BE%91%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4/LaTeX%20%E6%95%B0%E5%AD%A6%E5%85%AC%E5%BC%8F%E7%BC%96%E8%BE%91%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4.md)
- [法向量 & 超平面](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E6%95%B0%E5%AD%A6%E5%9F%BA%E7%A1%80/%E6%B3%95%E5%90%91%E9%87%8F%20%26%20%E8%B6%85%E5%B9%B3%E9%9D%A2.ipynb)
- [梯度 & 散度](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E6%95%B0%E5%AD%A6%E5%9F%BA%E7%A1%80/%E6%A2%AF%E5%BA%A6%20%26%20%E6%95%A3%E5%BA%A6.ipynb)

### 1.2 理论概念 & 模型基础

- [深入浅出人工智能：机器学习、深度学习、强化学习概览与对比](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E6%B7%B1%E5%85%A5%E6%B5%85%E5%87%BA%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%EF%BC%9A%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%E3%80%81%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E3%80%81%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0%E6%A6%82%E8%A7%88%E4%B8%8E%E5%AF%B9%E6%AF%94.md)
- [深度学习的历史，现状与发展](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E7%9A%84%E5%8E%86%E5%8F%B2%EF%BC%8C%E7%8E%B0%E7%8A%B6%E4%B8%8E%E5%8F%91%E5%B1%95.md)
- [一张图搞定：方差、偏差、欠拟合、过拟合](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E4%B8%80%E5%BC%A0%E5%9B%BE%E6%90%9E%E5%AE%9A%EF%BC%9A%E6%96%B9%E5%B7%AE%E3%80%81%E5%81%8F%E5%B7%AE%E3%80%81%E6%AC%A0%E6%8B%9F%E5%90%88%E3%80%81%E8%BF%87%E6%8B%9F%E5%90%88/%E4%B8%80%E5%BC%A0%E5%9B%BE%E6%90%9E%E5%AE%9A%EF%BC%9A%E6%96%B9%E5%B7%AE%E3%80%81%E5%81%8F%E5%B7%AE%E3%80%81%E6%AC%A0%E6%8B%9F%E5%90%88%E3%80%81%E8%BF%87%E6%8B%9F%E5%90%88.md)
- [全面认识感知机（perceptron）](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E5%85%A8%E9%9D%A2%E8%AE%A4%E8%AF%86%E6%84%9F%E7%9F%A5%E6%9C%BA/%E5%85%A8%E9%9D%A2%E8%AE%A4%E8%AF%86%E6%84%9F%E7%9F%A5%E6%9C%BA.ipynb)
- [【Lab】使用 PyTorch 构建 CNN 模型：识别 MNIST 手写数字](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E3%80%90Lab%E3%80%91%E4%BD%BF%E7%94%A8%20PyTorch%20%E6%9E%84%E5%BB%BA%20CNN%20%E6%A8%A1%E5%9E%8B%EF%BC%9A%E8%AF%86%E5%88%AB%20MNIST%20%E6%89%8B%E5%86%99%E6%95%B0%E5%AD%97/%E3%80%90Lab%E3%80%91%E4%BD%BF%E7%94%A8%20PyTorch%20%E6%9E%84%E5%BB%BA%20CNN%20%E6%A8%A1%E5%9E%8B%EF%BC%9A%E8%AF%86%E5%88%AB%20MNIST%20%E6%89%8B%E5%86%99%E6%95%B0%E5%AD%97.ipynb)
- [深入浅出理解生成对抗网络 (GAN)](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0%20%26%20%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E7%B3%BB%E5%88%97/%E6%B7%B1%E5%85%A5%E6%B5%85%E5%87%BA%E7%90%86%E8%A7%A3%E7%94%9F%E6%88%90%E5%AF%B9%E6%8A%97%E7%BD%91%E7%BB%9C%20(GAN)/%E6%B7%B1%E5%85%A5%E6%B5%85%E5%87%BA%E7%90%86%E8%A7%A3%E7%94%9F%E6%88%90%E5%AF%B9%E6%8A%97%E7%BD%91%E7%BB%9C%20(GAN).ipynb)

### 1.3 Red Hat AI

- [【Lab】Red Hat LightSpeed 推理环境离线部署](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Red%20Hat%20LightSpeed%20%E6%8E%A8%E7%90%86%E7%8E%AF%E5%A2%83%E7%A6%BB%E7%BA%BF%E9%83%A8%E7%BD%B2/Red%20Hat%20LightSpeed%20%E6%8E%A8%E7%90%86%E7%8E%AF%E5%A2%83%E7%A6%BB%E7%BA%BF%E9%83%A8%E7%BD%B2.md) 
- [【精华】MLOps on RHOAI: RedHat OpenShift AI 介绍与安装](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/AI267v2.x-course/RHOAI-intro_install.ipynb)
- [【精华】MLOps on RHOAI: 机器学习概述 & 训练 & 评估](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/AI267v2.x-course/RHOAI-machine_learning.ipynb)
- [【精华】MLOps on RHOAI: 模型服务 & KServe & Knative](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/AI267v2.x-course/RHOAI-model_serving.ipynb)

## <img src="emoji/vllm-logo-text-light.png" style="width:5%"> 2. AI Infra & 大模型推理

- [【Lab】基于 Fedora42 WSL2 部署测试 vLLM 推理框架](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/%E5%9F%BA%E4%BA%8E%20Fedora42%20WSL2%20%E9%83%A8%E7%BD%B2%E6%B5%8B%E8%AF%95%20vLLM%20%E6%8E%A8%E7%90%86%E6%A1%86%E6%9E%B6/%E5%9F%BA%E4%BA%8E%20Fedora42%20WSL2%20%E9%83%A8%E7%BD%B2%E6%B5%8B%E8%AF%95%20vLLM%20%E6%8E%A8%E7%90%86%E6%A1%86%E6%9E%B6.md)
- [【Lab】vLLM 在 Windows11 中的部署与推理](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/vLLM%20%E5%9C%A8%20Windows11%20%E4%B8%AD%E7%9A%84%E9%83%A8%E7%BD%B2%E4%B8%8E%E6%8E%A8%E7%90%86/README.md)

## 🤖 3. AI 自动化流程（AIOps）

### 3.1 n8n 自动化工作流实战

- [实战1：n8n 重要概念与设置](https://github.com/Alberthua-Perl/tech-docs/blob/master/n8n%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%AE%9E%E6%88%98/%E5%AE%9E%E6%88%981%EF%BC%9An8n%20%E9%87%8D%E8%A6%81%E6%A6%82%E5%BF%B5%E4%B8%8E%E8%AE%BE%E7%BD%AE/%E5%AE%9E%E6%88%981%EF%BC%9An8n%20%E9%87%8D%E8%A6%81%E6%A6%82%E5%BF%B5%E4%B8%8E%E8%AE%BE%E7%BD%AE.md)
- [实战2：n8n 工作流平台部署安装](https://github.com/Alberthua-Perl/tech-docs/blob/master/n8n%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%AE%9E%E6%88%98/%E5%AE%9E%E6%88%982%EF%BC%9An8n%20%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%B9%B3%E5%8F%B0%E9%83%A8%E7%BD%B2%E5%AE%89%E8%A3%85/%E5%AE%9E%E6%88%982%EF%BC%9An8n%20%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%B9%B3%E5%8F%B0%E9%83%A8%E7%BD%B2%E5%AE%89%E8%A3%85.md)
- [实战3：n8n 客户邮件自动收发与飞书通知响应](https://github.com/Alberthua-Perl/tech-docs/blob/master/n8n%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%AE%9E%E6%88%98/%E5%AE%9E%E6%88%983%EF%BC%9An8n%20%E5%AE%A2%E6%88%B7%E9%82%AE%E4%BB%B6%E8%87%AA%E5%8A%A8%E6%94%B6%E5%8F%91%E4%B8%8E%E9%A3%9E%E4%B9%A6%E9%80%9A%E7%9F%A5%E5%93%8D%E5%BA%94/%E5%AE%9E%E6%88%983%EF%BC%9An8n%20%E5%AE%A2%E6%88%B7%E9%82%AE%E4%BB%B6%E8%87%AA%E5%8A%A8%E6%94%B6%E5%8F%91%E4%B8%8E%E9%A3%9E%E4%B9%A6%E9%80%9A%E7%9F%A5%E5%93%8D%E5%BA%94.md)
- [实战4：n8n 构建 AI 会话智能体](https://github.com/Alberthua-Perl/tech-docs/blob/master/n8n%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%AE%9E%E6%88%98/%E5%AE%9E%E6%88%984%EF%BC%9An8n%20%E6%9E%84%E5%BB%BA%20AI%20%E4%BC%9A%E8%AF%9D%E6%99%BA%E8%83%BD%E4%BD%93/%E5%AE%9E%E6%88%984%EF%BC%9An8n%20%E6%9E%84%E5%BB%BA%20AI%20%E4%BC%9A%E8%AF%9D%E6%99%BA%E8%83%BD%E4%BD%93.md)

### 3.2 RAG & Agent

- <img src="emoji/llama-logo.jpg" style="width:1.5%"> [Agentic RAG 混合检索知识库体系构建实践](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%A4%A7%E6%A8%A1%E5%9E%8B%20AIOps%20%E5%AE%9E%E8%B7%B5/Agentic%20RAG%20%E6%B7%B7%E5%90%88%E6%A3%80%E7%B4%A2%E7%9F%A5%E8%AF%86%E5%BA%93%E4%BD%93%E7%B3%BB%E6%9E%84%E5%BB%BA%E5%AE%9E%E8%B7%B5/Agentic%20RAG%20%E6%B7%B7%E5%90%88%E6%A3%80%E7%B4%A2%E7%9F%A5%E8%AF%86%E5%BA%93%E4%BD%93%E7%B3%BB%E6%9E%84%E5%BB%BA%E5%AE%9E%E8%B7%B5.md)

## <img src="emoji/linux.png" style="width:2%"> 4. Linux 进阶之路

### 4.1 命令行与工具

- [Linux 基础命令快速入门](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E5%9F%BA%E7%A1%80%E5%91%BD%E4%BB%A4%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8.md)
- [Linux 与 Windows 系统工具与资源](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E4%B8%8E%20Windows%20%E7%B3%BB%E7%BB%9F%E5%B7%A5%E5%85%B7%E4%B8%8E%E8%B5%84%E6%BA%90/Linux%20%E4%B8%8E%20Windows%20%E7%B3%BB%E7%BB%9F%E5%B7%A5%E5%85%B7%E4%B8%8E%E8%B5%84%E6%BA%90.md)
- [RHEL9.3 与 SLE15SP6 系统使用对比](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/RHEL9.3%20%E4%B8%8E%20SLE15SP6%20%E7%B3%BB%E7%BB%9F%E4%BD%BF%E7%94%A8%E5%AF%B9%E6%AF%94/RHEL9.3%20%E4%B8%8E%20SLE15SP6%20%E7%B3%BB%E7%BB%9F%E4%BD%BF%E7%94%A8%E5%AF%B9%E6%AF%94.md)
- [find 与 locate 命令常用示例](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/find%20%E4%B8%8E%20locate%20%E5%91%BD%E4%BB%A4%E5%B8%B8%E7%94%A8%E7%A4%BA%E4%BE%8B.md)
- [Vim 常用方法汇总](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Vim%20%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%E6%B1%87%E6%80%BB/Vim%20%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%E6%B1%87%E6%80%BB.md)
- [Shell 脚本编程要点](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80/Shell%20%E8%84%9A%E6%9C%AC%E7%BC%96%E7%A8%8B/Shell%20%E8%84%9A%E6%9C%AC%E7%BC%96%E7%A8%8B.md)

### 4.2 系统故障排除

- [Linux 系统安装与启动引导及故障排查](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E5%AE%89%E8%A3%85%E4%B8%8E%E5%90%AF%E5%8A%A8%E5%BC%95%E5%AF%BC%E8%A6%81%E7%82%B9%E5%8F%8A%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5/Linux%20%E7%B3%BB%E7%BB%9F%E5%AE%89%E8%A3%85%E4%B8%8E%E5%90%AF%E5%8A%A8%E5%BC%95%E5%AF%BC%E8%A6%81%E7%82%B9%E5%8F%8A%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5.md)
- [【精华】Linux 常用排错工具与方法](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E5%B8%B8%E7%94%A8%E6%8E%92%E9%94%99%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%96%B9%E6%B3%95/Linux%20%E5%B8%B8%E7%94%A8%E6%8E%92%E9%94%99%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%96%B9%E6%B3%95.md)
- [【故障排除】容器内多版本 glibc 库调用冲突](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E5%B8%B8%E7%94%A8%E6%8E%92%E9%94%99%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%96%B9%E6%B3%95/%E3%80%90%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4%E3%80%91%E5%AE%B9%E5%99%A8%E5%86%85%E5%A4%9A%E7%89%88%E6%9C%AC%20glibc%20%E5%BA%93%E8%B0%83%E7%94%A8%E5%86%B2%E7%AA%81.md)
- [【故障排除】修复过期 CA 证书系统导致的 IdM 服务不可用](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4%EF%BC%9A%E4%BF%AE%E5%A4%8D%E8%BF%87%E6%9C%9F%20CA%20%E8%AF%81%E4%B9%A6%E7%B3%BB%E7%BB%9F%E5%AF%BC%E8%87%B4%E7%9A%84%20IdM%20%E6%9C%8D%E5%8A%A1%E4%B8%8D%E5%8F%AF%E7%94%A8/%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4%EF%BC%9A%E4%BF%AE%E5%A4%8D%E8%BF%87%E6%9C%9F%20CA%20%E8%AF%81%E4%B9%A6%E7%B3%BB%E7%BB%9F%E5%AF%BC%E8%87%B4%E7%9A%84%20IdM%20%E6%9C%8D%E5%8A%A1%E4%B8%8D%E5%8F%AF%E7%94%A8.md)

### 4.3 系统性能优化

- [📚 Linux 系统性能优化文档目录](https://github.com/Alberthua-Perl/tech-docs/tree/master/e-Books/performance)
- [【精华】Linux 系统性能优化白皮书](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6.md)
- [/proc 伪文件系统释义](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/proc%20%E4%BC%AA%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%E9%87%8A%E4%B9%89.md)
- [【精华】Linux 内核参数释义：CPU 篇](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%E5%86%85%E6%A0%B8%E5%8F%82%E6%95%B0%E9%87%8A%E4%B9%89_CPU.png)
- [【精华】Linux 内核参数释义：内存篇](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%E5%86%85%E6%A0%B8%E5%8F%82%E6%95%B0%E9%87%8A%E4%B9%89_Memory.png)
- [【精华】Linux 内核参数释义：网络篇](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%E5%86%85%E6%A0%B8%E5%8F%82%E6%95%B0%E9%87%8A%E4%B9%89_Network.png)
- [【精华】Linux 内核参数释义：文件系统篇](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%E5%86%85%E6%A0%B8%E5%8F%82%E6%95%B0%E9%87%8A%E4%B9%89_Filesystem.png)
- [【精华】Linux 性能分析工具：perf](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E4%B9%8B%20perf/Linux%20%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E4%B9%8B%20perf.md)
- [【精华】Linux 系统资源限制](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6/Linux%20%E7%B3%BB%E7%BB%9F%E8%B5%84%E6%BA%90%E9%99%90%E5%88%B6.md)
- [🏆 Linux CPU 性能优化实战：从应用、GCC、调度器到 CPU 绑定与内存分配器](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%B3%BB%E7%BB%9F%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E7%99%BD%E7%9A%AE%E4%B9%A6/Linux%20CPU%20%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E5%AE%9E%E6%88%98%EF%BC%9A%E4%BB%8E%E5%BA%94%E7%94%A8%E3%80%81GCC%E3%80%81%E8%B0%83%E5%BA%A6%E5%99%A8%E5%88%B0%20CPU%20%E7%BB%91%E5%AE%9A%E4%B8%8E%E5%86%85%E5%AD%98%E5%88%86%E9%85%8D%E5%99%A8/Linux%20CPU%20%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E5%AE%9E%E6%88%98%EF%BC%9A%E4%BB%8E%E5%BA%94%E7%94%A8%E3%80%81GCC%E3%80%81%E8%B0%83%E5%BA%A6%E5%99%A8%E5%88%B0%20CPU%20%E7%BB%91%E5%AE%9A%E4%B8%8E%E5%86%85%E5%AD%98%E5%88%86%E9%85%8D%E5%99%A8.md)
- [⚕️ Linux 磁盘性能测试：FIO & smartctl](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%A3%81%E7%9B%98%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95/Linux%20%E7%A3%81%E7%9B%98%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95.md)

### 4.4 系统安全加固

- [📚 Linux 系统安全相关文档目录](https://github.com/Alberthua-Perl/tech-docs/tree/master/e-Books/security)
- [【精华】Linux 进程权限的各类 UID 探讨](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E8%BF%9B%E7%A8%8B%E6%9D%83%E9%99%90%E7%9A%84%E5%90%84%E7%B1%BB%20UID%20%E6%8E%A2%E8%AE%A8/Linux%20%E8%BF%9B%E7%A8%8B%E6%9D%83%E9%99%90%E7%9A%84%E5%90%84%E7%B1%BB%20UID%20%E6%8E%A2%E8%AE%A8.md)
- [【精华】Linux 中通过 PAM 控制身份认证](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E4%B8%AD%E9%80%9A%E8%BF%87%20PAM%20%E6%8E%A7%E5%88%B6%E8%BA%AB%E4%BB%BD%E8%AE%A4%E8%AF%81/Linux%20%E4%B8%AD%E9%80%9A%E8%BF%87%20PAM%20%E6%8E%A7%E5%88%B6%E8%BA%AB%E4%BB%BD%E8%AE%A4%E8%AF%81.md)
- [【精华】Linux 中使用 AUDIT 记录系统事件](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E4%B8%AD%E4%BD%BF%E7%94%A8%20AUDIT%20%E8%AE%B0%E5%BD%95%E7%B3%BB%E7%BB%9F%E4%BA%8B%E4%BB%B6/Linux%20%E4%B8%AD%E4%BD%BF%E7%94%A8%20AUDIT%20%E8%AE%B0%E5%BD%95%E7%B3%BB%E7%BB%9F%E4%BA%8B%E4%BB%B6.md)
- [Linux 中使用 AIDE 监控文件系统更改](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E4%B8%AD%E4%BD%BF%E7%94%A8%20AIDE%20%E7%9B%91%E6%8E%A7%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%E6%9B%B4%E6%94%B9/Linux%20%E4%B8%AD%E4%BD%BF%E7%94%A8%20AIDE%20%E7%9B%91%E6%8E%A7%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%E6%9B%B4%E6%94%B9.md)
- [【精华】快速上手 SELinux 强化 Linux 安全性](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%20SELinux%20%E5%BC%BA%E5%8C%96%20Linux%20%E5%AE%89%E5%85%A8%E6%80%A7/%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%20SELinux%20%E5%BC%BA%E5%8C%96%20Linux%20%E5%AE%89%E5%85%A8%E6%80%A7.md)
- [OpenSSL 体系与证书管理](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/OpenSSL%20%E4%BD%93%E7%B3%BB%E4%B8%8E%E8%AF%81%E4%B9%A6%E7%AE%A1%E7%90%86/OpenSSL%20%E4%BD%93%E7%B3%BB%E4%B8%8E%E8%AF%81%E4%B9%A6%E7%AE%A1%E7%90%86.md)
- [【精华】一文厘清 HTTPS 原理与应用 (RHEL7.x)](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/%E4%B8%80%E6%96%87%E5%8E%98%E6%B8%85%20HTTPS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8/%E4%B8%80%E6%96%87%E5%8E%98%E6%B8%85%20HTTPS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%20(RHEL7.x).md)
- [【精华】一文厘清 HTTPS 原理与应用 (RHEL9.x)](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/%E4%B8%80%E6%96%87%E5%8E%98%E6%B8%85%20HTTPS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8/%E4%B8%80%E6%96%87%E5%8E%98%E6%B8%85%20HTTPS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%20(RHEL9.x).md)

### 4.5 磁盘 & 存储

- [NAS 存储实现类型对比](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/NAS%20%E5%AE%9E%E7%8E%B0%E7%B1%BB%E5%9E%8B%E5%AF%B9%E6%AF%94/NAS%20%E5%AD%98%E5%82%A8%E5%AE%9E%E7%8E%B0%E7%B1%BB%E5%9E%8B%E5%AF%B9%E6%AF%94.md)
- [Linux 块设备存储相关](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E5%9D%97%E8%AE%BE%E5%A4%87%E5%AD%98%E5%82%A8%E7%9B%B8%E5%85%B3/Linux%20%E5%9D%97%E8%AE%BE%E5%A4%87%E5%AD%98%E5%82%A8%E7%9B%B8%E5%85%B3.md)

### 4.6 网络 & Web

- [IPv6 概述](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/IPv6%20%E6%A6%82%E8%BF%B0.pdf)
- [【案例】Linux 网络配置与调试](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Linux%20%E7%BD%91%E7%BB%9C%E9%85%8D%E7%BD%AE%E4%B8%8E%E8%B0%83%E8%AF%95/Linux%20%E7%BD%91%E7%BB%9C%E9%85%8D%E7%BD%AE%E4%B8%8E%E8%B0%83%E8%AF%95.md)
- [RHEL 与 SuSE 链路聚合配置示例](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/RHEL%20%E4%B8%8E%20SuSE%20%E9%93%BE%E8%B7%AF%E8%81%9A%E5%90%88%E9%85%8D%E7%BD%AE%E7%A4%BA%E4%BE%8B.pdf)

## <img src="emoji/linux.png" style="width:2%"> 5. Linux 内核原理

- [【精华】Linux 内核内存管理集锦](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%86%85%E6%A0%B8%E5%8E%9F%E7%90%86/Linux%20%E5%86%85%E6%A0%B8%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86%E9%9B%86%E9%94%A6/Linux%20%E5%86%85%E6%A0%B8%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86%E9%9B%86%E9%94%A6.md)
- [【精华】Linux 内存管理全景图V2.0](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%86%85%E6%A0%B8%E5%8E%9F%E7%90%86/Linux%20%E5%86%85%E6%A0%B8%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86%E9%9B%86%E9%94%A6/images/Linux%20%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86%E5%85%A8%E6%99%AF%E5%9B%BEV2.0.png)

## <img src="emoji/linux_conf.png" style="width:3%"> 6. Linux 服务与配置

- [DHCP 原理与常规配置实现](https://github.com/Alberthua-Perl/sc-col/tree/master/dhcp-server-conf)
- [【精华】DNS 原理与常用配置实现](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/DNS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%B8%B8%E7%94%A8%E9%85%8D%E7%BD%AE%E5%AE%9E%E7%8E%B0/DNS%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%B8%B8%E7%94%A8%E9%85%8D%E7%BD%AE%E5%AE%9E%E7%8E%B0.md)
- [【精华】Apache HTTP Server 原理与常用配置实现](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/Apache%20HTTP%20Server%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%B8%B8%E7%94%A8%E9%85%8D%E7%BD%AE%E5%AE%9E%E7%8E%B0/Apache%20HTTP%20Server%20%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%B8%B8%E7%94%A8%E9%85%8D%E7%BD%AE%E5%AE%9E%E7%8E%B0.md)
- [FreeIPA 基本概念与部署](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/FreeIPA%20%E8%BA%AB%E4%BB%BD%E7%AE%A1%E7%90%86%E4%B8%8E%E8%AE%A4%E8%AF%81/FreeIPA%20%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5%E4%B8%8E%E9%83%A8%E7%BD%B2/FreeIPA%20%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5%E4%B8%8E%E9%83%A8%E7%BD%B2.md)
- [SAN 与 iSCSI 存储相关](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/SAN%20%E4%B8%8E%20iSCSI%20%E5%AD%98%E5%82%A8%E7%9B%B8%E5%85%B3/SAN%20%E4%B8%8E%20iSCSI%20%E5%AD%98%E5%82%A8%E7%9B%B8%E5%85%B3.md)
- [【案例】VMware Workstation 15 虚拟机迁移 ESXi 6.7.0 实施方法](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/VMware%20Workstation%2015%20%E8%99%9A%E6%8B%9F%E6%9C%BA%E8%BF%81%E7%A7%BB%20ESXi%206.7.0%20%E5%AE%9E%E6%96%BD%E6%96%B9%E6%B3%95/VMware%20Workstation%2015%20%E8%99%9A%E6%8B%9F%E6%9C%BA%E8%BF%81%E7%A7%BB%20ESXi%206.7.0%20%E5%AE%9E%E6%96%BD%E6%96%B9%E6%B3%95.md)
- [Red Hat Virtualization 4.1 基础架构与命令汇总](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E8%BF%9B%E9%98%B6/Red%20Hat%20Virtualization%204.1%20%E5%9F%BA%E7%A1%80%E6%9E%B6%E6%9E%84%E4%B8%8E%E5%91%BD%E4%BB%A4%E6%B1%87%E6%80%BB.pdf)
- [【Lab】一键部署二进制 Prometheus+Alertmanager+Granafa 监控平台](https://github.com/Alberthua-Perl/sc-col/tree/master/monitor)
- [Pacemaker 高可用集群原理与实践](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%85%8D%E7%BD%AE/Pacemaker%20%E9%AB%98%E5%8F%AF%E7%94%A8%E9%9B%86%E7%BE%A4%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Pacemaker%20%E9%AB%98%E5%8F%AF%E7%94%A8%E9%9B%86%E7%BE%A4%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5.md#corosync-%E4%BB%B2%E8%A3%81%E8%AE%A1%E7%AE%97)

## <img src="emoji/network_wired.png" style="width:2%"> 7. Linux 网络虚拟化

- [【精华】Linux NAT 与 Overlay 网络的实现](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/Linux%20NAT%20%E4%B8%8E%20Overlay%20%E7%BD%91%E7%BB%9C%E7%9A%84%E5%AE%9E%E7%8E%B0/Linux%20NAT%20%E4%B8%8E%20Overlay%20%E7%BD%91%E7%BB%9C%E7%9A%84%E5%AE%9E%E7%8E%B0.md)
- [Linux 路由转发与 SNAT 故障排查](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/Linux%20%E8%B7%AF%E7%94%B1%E8%BD%AC%E5%8F%91%E4%B8%8E%20SNAT%20%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5/Linux%20%E8%B7%AF%E7%94%B1%E8%BD%AC%E5%8F%91%E4%B8%8E%20SNAT%20%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5.md)

### <img src="emoji/network_status_check.png" style="width:2%"> 7.1 OVN 开放虚拟网络

- [OVN 实践：Open Virtual Network 概述与分析](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9AOpen%20Virtual%20Network%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%88%86%E6%9E%90/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9AOpen%20Virtual%20Network%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%88%86%E6%9E%90.md)
- [【Lab】OVN 实践：配置 OVN 逻辑交换机](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9A%E9%85%8D%E7%BD%AE%20OVN%20%E9%80%BB%E8%BE%91%E4%BA%A4%E6%8D%A2%E6%9C%BA/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9A%E9%85%8D%E7%BD%AE%20OVN%20%E9%80%BB%E8%BE%91%E4%BA%A4%E6%8D%A2%E6%9C%BA.md)
- [【Lab】OVN 实践：配置 OVN 逻辑路由器](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9A%E9%85%8D%E7%BD%AE%20OVN%20%E9%80%BB%E8%BE%91%E8%B7%AF%E7%94%B1%E5%99%A8/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9A%E9%85%8D%E7%BD%AE%20OVN%20%E9%80%BB%E8%BE%91%E8%B7%AF%E7%94%B1%E5%99%A8.md)

### <img src="emoji/openstack2.png" style="width:2%"> 7.2 OpenStack 网络架构

- [【精华】OpenStack Newton 版网络模型与架构概述](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/OpenStack%20Newton%20%E7%89%88%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%9E%B6%E6%9E%84%E6%A6%82%E8%BF%B0/OpenStack%20Newton%20%E7%89%88%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%9E%B6%E6%9E%84%E6%A6%82%E8%BF%B0.md)
- [【精华】OVN 实践：OVN 在 OpenStack 中的集成与流表分析](https://github.com/Alberthua-Perl/tech-docs/blob/master/Linux%20%E7%BD%91%E7%BB%9C%E8%99%9A%E6%8B%9F%E5%8C%96/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9AOVN%20%E5%9C%A8%20OpenStack%20%E4%B8%AD%E7%9A%84%E9%9B%86%E6%88%90%E4%B8%8E%E6%B5%81%E8%A1%A8%E5%88%86%E6%9E%90/OVN%20%E5%AE%9E%E8%B7%B5%EF%BC%9AOVN%20%E5%9C%A8%20OpenStack%20%E4%B8%AD%E7%9A%84%E9%9B%86%E6%88%90%E4%B8%8E%E6%B5%81%E8%A1%A8%E5%88%86%E6%9E%90.md#-6ovn-%E8%87%AA%E6%9C%8D%E5%8A%A1%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%BC%8F%E7%9A%84-ovs-%E6%B5%81%E8%A1%A8%E5%88%86%E6%9E%90)

## <img src="emoji/golang.png" style="width:2%"> 8. Golang 编程实践

- [Go 语言开发环境部署](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80/Go%20%E8%AF%AD%E8%A8%80%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2/Go%20%E8%AF%AD%E8%A8%80%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2.md)

## <img src="emoji/docker.png" style="width:3%"> 9. 容器技术原理与实践

### 9.1 概述

- [虚拟化、云计算与云原生的联系与区别](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/%E8%99%9A%E6%8B%9F%E5%8C%96%E3%80%81%E4%BA%91%E8%AE%A1%E7%AE%97%E4%B8%8E%E4%BA%91%E5%8E%9F%E7%94%9F%E7%9A%84%E8%81%94%E7%B3%BB%E4%B8%8E%E5%8C%BA%E5%88%AB.md)
- [【精华】容器运行时 runtime 演进与架构概述](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/%E5%AE%B9%E5%99%A8%E8%BF%90%E8%A1%8C%E6%97%B6%20runtime%20%E6%BC%94%E8%BF%9B%E4%B8%8E%E6%9E%B6%E6%9E%84%E6%A6%82%E8%BF%B0.md)

### 9.2 Docker 容器运行时

- [Docker 容器架构概述](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Docker%E5%AE%B9%E5%99%A8%E6%9E%B6%E6%9E%84%E6%A6%82%E8%BF%B0.pdf)
- [Docker 容器基础与命令汇总](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Docker%E5%AE%B9%E5%99%A8%E5%9F%BA%E7%A1%80%E4%B8%8E%E5%91%BD%E4%BB%A4%E6%B1%87%E6%80%BB.pdf)
- [Docker 网络模式与命令汇总](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Docker%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%BC%8F%E4%B8%8E%E5%91%BD%E4%BB%A4%E6%B1%87%E6%80%BB.pdf)
- [Docker 存储模式与命令汇总](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Docker%E5%AD%98%E5%82%A8%E6%A8%A1%E5%BC%8F%E4%B8%8E%E5%91%BD%E4%BB%A4%E6%B1%87%E6%80%BB.pdf)

### <img src="emoji/podman.png" style="width:2%"> 9.3 Podman 容器运行时

- [【精华】Podman 容器原理与使用 (1)](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Podman%20%E5%AE%B9%E5%99%A8%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8/Podman%20%E5%AE%B9%E5%99%A8%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8%EF%BC%881%EF%BC%89.md)
- [【精华】Podman 容器原理与使用 (2)](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Podman%20%E5%AE%B9%E5%99%A8%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8/Podman%20%E5%AE%B9%E5%99%A8%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8%EF%BC%882%EF%BC%89.md)
- [【Lab】部署 LogAnalyzer 可视化管理与分析日志](https://github.com/Alberthua-Perl/sc-col/tree/master/rsyslog-loganalyzer-viewer)
- [Red Hat Quay v3 registry 原理与实现](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Red%20Hat%20Quay%20v3%20registry%20%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E7%8E%B0.md)
- [【精华】Skopeo 镜像工具与容器镜像格式的原理与使用](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%AE%B9%E5%99%A8%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86%E4%B8%8E%E5%AE%9E%E8%B7%B5/Skopeo%20%E9%95%9C%E5%83%8F%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%AE%B9%E5%99%A8%E9%95%9C%E5%83%8F%E6%A0%BC%E5%BC%8F%E7%9A%84%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8/Skopeo%20%E9%95%9C%E5%83%8F%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%AE%B9%E5%99%A8%E9%95%9C%E5%83%8F%E6%A0%BC%E5%BC%8F%E7%9A%84%E5%8E%9F%E7%90%86%E4%B8%8E%E4%BD%BF%E7%94%A8.md)

## <img src="emoji/kubernetes.png" style="width:2%"> 10. Kubernetes

- [【Lab】minikube 快速上手管理 Kubernetes 集群](https://github.com/Alberthua-Perl/tech-docs/blob/master/Kubernetes/minukube%20%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E7%AE%A1%E7%90%86%20Kubernetes%20%E9%9B%86%E7%BE%A4/minikube%20%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E7%AE%A1%E7%90%86%20Kubernetes%20%E9%9B%86%E7%BE%A4.md)
- [【案例】Kani：Ansible 快速部署与管理 Kubernetes v1.22.1](https://github.com/Alberthua-Perl/kani)
- [Kubernetes 集群与资源管理基础](https://github.com/Alberthua-Perl/tech-docs/blob/master/Kubernetes/Kubernetes%20%E9%9B%86%E7%BE%A4%E4%B8%8E%E8%B5%84%E6%BA%90%E7%AE%A1%E7%90%86%E5%9F%BA%E7%A1%80/Kubernetes%20%E9%9B%86%E7%BE%A4%E4%B8%8E%E8%B5%84%E6%BA%90%E7%AE%A1%E7%90%86%E5%9F%BA%E7%A1%80.md)
- [【Lab】kubeadm 更新 Kubernetes 集群到期证书](https://github.com/Alberthua-Perl/tech-docs/blob/master/Kubernetes/kubeadm%20%E6%9B%B4%E6%96%B0%20Kubernetes%20%E9%9B%86%E7%BE%A4%E5%88%B0%E6%9C%9F%E8%AF%81%E4%B9%A6.md)
- [【Lab】使用 NFS-Client Privisioner 实现 StorageClass 的 PV 动态分配](https://github.com/Alberthua-Perl/go-kubernetes-learn-path/tree/hotfixes/nfs-provisioned-storageclass)
- [【Lab】Kubernetes 中部署 Rocket.Chat 与 MongoDB 实时交流平台](https://github.com/Alberthua-Perl/go-kubernetes-learn-path/tree/hotfixes/rocketchat-mongo-statefulset-app)
- [【精华】解析 Kubernetes Operator 工作原理](https://github.com/Alberthua-Perl/tech-docs/blob/master/Kubernetes/%E8%A7%A3%E6%9E%90%20Kubernetes%20Operator%20%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86/%E8%A7%A3%E6%9E%90%20Kubernetes%20Operator%20%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.md)

## <img src="emoji/openshift.png" style="width:2%"> 11. Red Hat OpenShift 容器云平台

- [【精华】Fedora CoreOS 与 RHCOS 概述与应用](https://github.com/Alberthua-Perl/tech-docs/blob/master/RedHat%20OpenShift%20Container%20Platform/Fedora%20CoreOS%20%E4%B8%8E%20RHCOS%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%BA%94%E7%94%A8/Fedora%20CoreOS%20%E4%B8%8E%20RHCOS%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%BA%94%E7%94%A8.md)

### 11.1 OpenShift 单节点开发环境部署

- [OpenShift v4.x all-in-one (AIO) 部署与配置](https://github.com/Alberthua-Perl/tech-docs/blob/master/RedHat%20OpenShift%20Container%20Platform/OpenShift%20v4.x%20all-in-one%20(AIO)%20%E9%83%A8%E7%BD%B2%E4%B8%8E%E9%85%8D%E7%BD%AE/OpenShift%20v4.x%20all-in-one%20(AIO)%20%E9%83%A8%E7%BD%B2%E4%B8%8E%E9%85%8D%E7%BD%AE.md)
- [【精华】Red Hat OpenShift Local (CRC) v2.35 部署与管理](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/Red%20Hat%20OpenShift%20Local%20(CRC)%20v2.35%20%E9%83%A8%E7%BD%B2%E4%B8%8E%E7%AE%A1%E7%90%86.md)
- [【精华】基于 RHEL9.3 的 Red Hat MicroShift v4.15 部署与管理](https://github.com/Alberthua-Perl/tech-docs/blob/master/RedHat%20OpenShift%20Container%20Platform/%E5%9F%BA%E4%BA%8E%20RHEL9.3%20%E7%9A%84%20Red%20Hat%20MicroShift%20v4.15%20%E9%83%A8%E7%BD%B2%E4%B8%8E%E7%AE%A1%E7%90%86/%E5%9F%BA%E4%BA%8E%20RHEL9.3%20%E7%9A%84%20Red%20Hat%20MicroShift%20v4.15%20%E9%83%A8%E7%BD%B2%E4%B8%8E%E7%AE%A1%E7%90%86.md)

### 11.2 基础架构原理 & 应用构建发布

- [DO285 Learning Notes (by Sreejith)](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/DO285%20Learning%20Notes%20(by%20Sreejith).md)
- [【精华】OpenShift 集群架构与运维](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E9%9B%86%E7%BE%A4%E6%9E%B6%E6%9E%84%E4%B8%8E%E8%BF%90%E7%BB%B4/OpenShift%20%E9%9B%86%E7%BE%A4%E6%9E%B6%E6%9E%84%E4%B8%8E%E8%BF%90%E7%BB%B4.md)
- [【精华】OpenShift 资源对象详解](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E8%B5%84%E6%BA%90%E5%AF%B9%E8%B1%A1%E8%AF%A6%E8%A7%A3/OpenShift%20%E8%B5%84%E6%BA%90%E5%AF%B9%E8%B1%A1%E8%AF%A6%E8%A7%A3.md)
- [【精华】OpenShift 网络原理与运维](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E7%BD%91%E7%BB%9C%E5%8E%9F%E7%90%86%E4%B8%8E%E8%BF%90%E7%BB%B4/OpenShift%20%E7%BD%91%E7%BB%9C%E5%8E%9F%E7%90%86%E4%B8%8E%E8%BF%90%E7%BB%B4.md)
- [【精华】OpenShift 应用构建与部署](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E5%BA%94%E7%94%A8%E6%9E%84%E5%BB%BA%E4%B8%8E%E9%83%A8%E7%BD%B2/OpenShift%20%E5%BA%94%E7%94%A8%E6%9E%84%E5%BB%BA%E4%B8%8E%E9%83%A8%E7%BD%B2.md)
- [【精华】OpenShift 虚拟化与实践](https://github.com/Alberthua-Perl/tech-docs/blob/master/OpenShift%20%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E5%AE%9E%E8%B7%B5/OpenShift%20%E8%99%9A%E6%8B%9F%E5%8C%96%E4%B8%8E%E5%AE%9E%E8%B7%B5/OpenShift%20%E8%99%9A%E6%8B%9F%E5%8C%96%E4%B8%8E%E5%AE%9E%E8%B7%B5.md)
- [【精华】S2I 基本原理与应用构建部署示例](https://github.com/Alberthua-Perl/tech-docs/blob/master/RedHat%20OpenShift%20Container%20Platform/S2I%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E6%9E%84%E5%BB%BA%E9%83%A8%E7%BD%B2%E7%A4%BA%E4%BE%8B/S2I%20%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86%E4%B8%8E%E5%BA%94%E7%94%A8%E6%9E%84%E5%BB%BA%E9%83%A8%E7%BD%B2%E7%A4%BA%E4%BE%8B.md)
- [【Lab】Red Hat OpenShift v3 中 WordPress-MySQL Blog 应用的部署实现](https://github.com/Alberthua-Perl/go-kubernetes-learn-path/tree/hotfixes/wordpress-mysql-blog-app)

## <img src="emoji/blob_octopus.png" style="width:2%"> 12. Ceph 分布式存储

- [【精华】Red Hat Ceph Storage v5.0 常用命令与运维](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%88%86%E5%B8%83%E5%BC%8F%E5%AD%98%E5%82%A8/Red%20Hat%20Ceph%20Storage%20v5.0%20%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4%E4%B8%8E%E8%BF%90%E7%BB%B4/Red%20Hat%20Ceph%20Storage%20v5.0%20%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4%E4%B8%8E%E8%BF%90%E7%BB%B4.md)
- [【精华】Ceph CRUSH map 概述与实现](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%88%86%E5%B8%83%E5%BC%8F%E5%AD%98%E5%82%A8/Ceph%20CRUSH%20map%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%AE%9E%E7%8E%B0/Ceph%20CRUSH%20map%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E5%AE%9E%E7%8E%B0.md)
- [【精华】Ceph 存储配置参数释义](https://github.com/Alberthua-Perl/tech-docs/blob/master/%E5%88%86%E5%B8%83%E5%BC%8F%E5%AD%98%E5%82%A8/Ceph%20%E5%AD%98%E5%82%A8%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E9%87%8A%E4%B9%89_20250427%E6%9B%B4%E6%96%B0.png)

## <img src="emoji/python.png" style="width:2%"> 13. Python 编程实践

- [Lesson 1. Hello World](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%201.%20Hello%20World.ipynb)
- [Lesson 2. 数值型对象的创建方法](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%202.%20%E6%95%B0%E5%80%BC%E5%9E%8B%E5%AF%B9%E8%B1%A1%E7%9A%84%E5%88%9B%E5%BB%BA%E6%96%B9%E6%B3%95.ipynb)
- [Lesson 3. 数值型对象的科学运算](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%203.%20%E6%95%B0%E5%80%BC%E5%9E%8B%E5%AF%B9%E8%B1%A1%E7%9A%84%E7%A7%91%E5%AD%A6%E8%BF%90%E7%AE%97.ipynb)
- [Lesson 4. 布尔型对象](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%204.%20%E5%B8%83%E5%B0%94%E5%9E%8B%E5%AF%B9%E8%B1%A1.ipynb)
- [Lesson 5. 字符串型对象的创建](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%205.%20%E5%AD%97%E7%AC%A6%E4%B8%B2%E5%9E%8B%E5%AF%B9%E8%B1%A1%E7%9A%84%E5%88%9B%E5%BB%BA.ipynb)
- [Lesson 6. 字符串索引](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%206.%20%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%B4%A2%E5%BC%95.ipynb)
- [Lesson 7. 字符串的常用方法（一）](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%207.%20%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%EF%BC%88%E4%B8%80%EF%BC%89.ipynb)
- [Lesson 8. 字符串常用方法（二）](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%208.%20%E5%AD%97%E7%AC%A6%E4%B8%B2%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%EF%BC%88%E4%BA%8C%EF%BC%89.ipynb)
- [Lesson 9. 列表的索引](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%209.%20%E5%88%97%E8%A1%A8%E7%9A%84%E7%B4%A2%E5%BC%95.ipynb)
- [Lesson 10. 列表的常用方法（一）](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2010.%20%E5%88%97%E8%A1%A8%E7%9A%84%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%EF%BC%88%E4%B8%80%EF%BC%89.ipynb)
- [Lesson 11. 列表常用方法（二）](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2011.%20%E5%88%97%E8%A1%A8%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95%EF%BC%88%E4%BA%8C%EF%BC%89.ipynb)
- [Lesson 12. 元组对象的创建和索引](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2012.%20%E5%85%83%E7%BB%84%E5%AF%B9%E8%B1%A1%E7%9A%84%E5%88%9B%E5%BB%BA%E5%92%8C%E7%B4%A2%E5%BC%95.ipynb)
- [Lesson 13. 元组的常用方法](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2013.%20%E5%85%83%E7%BB%84%E7%9A%84%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95.ipynb)
- [Lesson 14. 字典对象的创建和索引](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2014.%20%E5%AD%97%E5%85%B8%E5%AF%B9%E8%B1%A1%E7%9A%84%E5%88%9B%E5%BB%BA%E5%92%8C%E7%B4%A2%E5%BC%95.ipynb)
- [Lesson 15. 字典的常用方法](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2015.%20%E5%AD%97%E5%85%B8%E7%9A%84%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95.ipynb)
- [Lesson 16. 集合的创建](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2016.%20%E9%9B%86%E5%90%88%E7%9A%84%E5%88%9B%E5%BB%BA.ipynb)
- [Lesson 17. 集合的常用方法](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2017.%20%E9%9B%86%E5%90%88%E7%9A%84%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95.ipynb)
- [Lesson 18. 冻集合的创建与使用](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2018.%20%E5%86%BB%E9%9B%86%E5%90%88%E7%9A%84%E5%88%9B%E5%BB%BA%E4%B8%8E%E4%BD%BF%E7%94%A8.ipynb)
- [Lesson 19. 控制语句（一）：判别语句](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2019.%20%E6%8E%A7%E5%88%B6%E8%AF%AD%E5%8F%A5%EF%BC%88%E4%B8%80%EF%BC%89%EF%BC%9A%E5%88%A4%E5%88%AB%E8%AF%AD%E5%8F%A5.ipynb)
- [Lesson 20. 控制语句（二）：循环语句](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2020.%20%E6%8E%A7%E5%88%B6%E8%AF%AD%E5%8F%A5%EF%BC%88%E4%BA%8C%EF%BC%89%EF%BC%9A%E5%BE%AA%E7%8E%AF%E8%AF%AD%E5%8F%A5.ipynb)
- [Lesson 21. 控制语句（三）：条件循环](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2021.%20%E6%8E%A7%E5%88%B6%E8%AF%AD%E5%8F%A5%EF%BC%88%E4%B8%89%EF%BC%89%EF%BC%9A%E6%9D%A1%E4%BB%B6%E5%BE%AA%E7%8E%AF.ipynb)
- [Lesson 22. 函数（一）：函数的使用](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2022.%20%E5%87%BD%E6%95%B0%EF%BC%88%E4%B8%80%EF%BC%89%EF%BC%9A%E5%87%BD%E6%95%B0%E7%9A%84%E4%BD%BF%E7%94%A8.ipynb)
- [Lesson 23. 函数（二）：函数的参数](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2023.%20%E5%87%BD%E6%95%B0%EF%BC%88%E4%BA%8C%EF%BC%89%EF%BC%9A%E5%87%BD%E6%95%B0%E7%9A%84%E5%8F%82%E6%95%B0.ipynb)
- [Lesson 24. 函数（三）：变量作用域与 lambda 函数](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2024.%20%E5%87%BD%E6%95%B0%EF%BC%88%E4%B8%89%EF%BC%89%EF%BC%9A%E5%8F%98%E9%87%8F%E4%BD%9C%E7%94%A8%E5%9F%9F%E4%B8%8E%20lambda%20%E5%87%BD%E6%95%B0.ipynb)
- [Lesson 25. 类的创建](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2025.%20%E7%B1%BB%E7%9A%84%E5%88%9B%E5%BB%BA.ipynb)
- [Lesson 26. 类的方法和继承](https://github.com/Alberthua-Perl/python-project-demo/blob/develop/Python%20%E7%BC%96%E7%A8%8B%E5%9F%BA%E7%A1%80/Lesson%2026.%20%E7%B1%BB%E7%9A%84%E6%96%B9%E6%B3%95%E5%92%8C%E7%BB%A7%E6%89%BF.ipynb)

## <img src="emoji/devops.png" style="width:2%"> 14. DevOps 技术栈

- [【精华】Git 基础进阶与场景实践](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Git%20%E5%9F%BA%E7%A1%80%E8%BF%9B%E9%98%B6%E4%B8%8E%E5%9C%BA%E6%99%AF%E5%AE%9E%E8%B7%B5/Git%20%E5%9F%BA%E7%A1%80%E8%BF%9B%E9%98%B6%E4%B8%8E%E5%9C%BA%E6%99%AF%E5%AE%9E%E8%B7%B5.md)

### <img src="emoji/jenkins.png" style="width:2%"> 14.1 [【Lab】Jenkins 的 CI/CD 之旅 —— 构建发布容器化 Node.js、Python 与 Java 应用](https://github.com/Alberthua-Perl/tech-docs/tree/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85)

- [GitHub 与 GitLab 基础与常规应用](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/GitHub%20%E4%B8%8E%20GitLab%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E5%B8%B8%E8%A7%84%E4%BD%BF%E7%94%A8/GitHub%20%E4%B8%8E%20GitLab%20%E5%9F%BA%E7%A1%80%E4%B8%8E%E5%B8%B8%E8%A7%84%E4%BD%BF%E7%94%A8.md)
- [Jenkins 概述与部署](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/Jenkins%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E9%83%A8%E7%BD%B2/Jenkins%20%E6%A6%82%E8%BF%B0%E4%B8%8E%E9%83%A8%E7%BD%B2.md)
- [Jenkins 分布式构建环境](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/Jenkins%20%E5%88%86%E5%B8%83%E5%BC%8F%E6%9E%84%E5%BB%BA%E7%8E%AF%E5%A2%83/Jenkins%20%E5%88%86%E5%B8%83%E5%BC%8F%E6%9E%84%E5%BB%BA%E7%8E%AF%E5%A2%83.md)
- [流水线作业 (Pipeline Job) 与 Pipeline 语法](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/%E6%B5%81%E6%B0%B4%E7%BA%BF%E4%BD%9C%E4%B8%9A%E4%B8%8E%20Pipeline%20%E8%AF%AD%E6%B3%95/%E6%B5%81%E6%B0%B4%E7%BA%BF%E4%BD%9C%E4%B8%9A%E4%B8%8E%20Pipeline%20%E8%AF%AD%E6%B3%95.md)
- [Nexus3 的部署与私服设置](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/Nexus3%20%E7%9A%84%E9%83%A8%E7%BD%B2%E4%B8%8E%E7%A7%81%E6%9C%8D%E8%AE%BE%E7%BD%AE/Nexus3%20%E7%9A%84%E9%83%A8%E7%BD%B2%E4%B8%8E%E7%A7%81%E6%9C%8D%E8%AE%BE%E7%BD%AE.md)
- [Node.js 之 npm 常用方法](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/Jenkins%20%E7%9A%84%20CICD%20%E4%B9%8B%E6%97%85/Node.js%20%E4%B9%8B%20npm%20%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95/Node.js%20%E4%B9%8B%20npm%20%E5%B8%B8%E7%94%A8%E6%96%B9%E6%B3%95.md)

### 14.2 简易 CI/CD 平台部署与 Java 应用发布【两种方式】

- [【二进制部署】基于 GitLab + Jenkins + Harbor + Podman 的 Java 应用 CI/CD 示例](https://github.com/Alberthua-Perl/tech-docs/blob/master/DevOps%20%E6%8A%80%E6%9C%AF%E6%A0%88/%E5%9F%BA%E4%BA%8E%20GitLab%20%2B%20Jenkins%20%2B%20Harbor%20%2B%20Podman%20%E7%9A%84%20CICD%20%E7%A4%BA%E4%BE%8B/%E5%9F%BA%E4%BA%8E%20GitLab%20%2B%20Jenkins%20%2B%20Harbor%20%2B%20Podman%20%E7%9A%84%20CICD%20%E7%A4%BA%E4%BE%8B.md)
- [【Ansible 部署】Deploy and manage GitLab-CE and Jenkins CI platform by Ansible](https://github.com/Alberthua-Perl/ansible-demo/tree/master/ansible-cicd-plt)

## <img src="emoji/ansible.png" style="width:2%"> 15. Ansible & AAP 进阶之路

### 15.1 社区版本实践

- [【精华】SLE15SP6 中实践 ansible-navigator 与 EE 容器镜像](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/SLE15SP6%20%E4%B8%AD%E5%AE%9E%E8%B7%B5%20ansible-navigator%20%E4%B8%8E%20EE%20%E5%AE%B9%E5%99%A8%E9%95%9C%E5%83%8F.md)
- [【英文版】VSCode 利用 ansible-dev-tools 容器进行 Ansible Playbook 开发](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/vscode-ansible-dev-container-en.png)
- [【中文版】VSCode 利用 ansible-dev-tools 容器进行 Ansible Playbook 开发](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/vscode-ansible-dev-container-zh_CN.png)
- [RHEL10 中直接运行 ansible-navigator 故障排除](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/RHEL10%20%E4%B8%AD%E7%9B%B4%E6%8E%A5%E8%BF%90%E8%A1%8C%20ansible-navigator%20%E6%95%85%E9%9A%9C%E6%8E%92%E9%99%A4.png)

### 15.2 Ansible 自动化进阶实践

- [1. 利用推荐做法进行 Playbook 开发](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(1)%20-%20%E5%88%A9%E7%94%A8%E6%8E%A8%E8%8D%90%E5%81%9A%E6%B3%95%E8%BF%9B%E8%A1%8C%20Playbook%20%E5%BC%80%E5%8F%91/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(1)%20-%20%E5%88%A9%E7%94%A8%E6%8E%A8%E8%8D%90%E5%81%9A%E6%B3%95%E8%BF%9B%E8%A1%8C%20Playbook%20%E5%BC%80%E5%8F%91.md)
- [2. 管理清单](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(2)%20-%20%E7%AE%A1%E7%90%86%E6%B8%85%E5%8D%95/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(2)%20-%20%E7%AE%A1%E7%90%86%E6%B8%85%E5%8D%95.md)
- [3. 管理任务执行](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(3)%20-%20%E7%AE%A1%E7%90%86%E4%BB%BB%E5%8A%A1%E6%89%A7%E8%A1%8C/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(3)%20-%20%E7%AE%A1%E7%90%86%E4%BB%BB%E5%8A%A1%E6%89%A7%E8%A1%8C.md)
- [4. 过滤器、插件与高级循环](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(4)%20-%20%E8%BF%87%E6%BB%A4%E5%99%A8%E3%80%81%E6%8F%92%E4%BB%B6%E4%B8%8E%E9%AB%98%E7%BA%A7%E5%BE%AA%E7%8E%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(4)%20-%20%E8%BF%87%E6%BB%A4%E5%99%A8%E3%80%81%E6%8F%92%E4%BB%B6%E4%B8%8E%E9%AB%98%E7%BA%A7%E5%BE%AA%E7%8E%AF.md)
- [5. 协调滚动更新](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(5)%20-%20%E5%8D%8F%E8%B0%83%E6%BB%9A%E5%8A%A8%E6%9B%B4%E6%96%B0/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(5)%20-%20%E5%8D%8F%E8%B0%83%E6%BB%9A%E5%8A%A8%E6%9B%B4%E6%96%B0.md)
- [6. 使用 Ansible 自动化平台 2.0 开发 Playbook](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(6)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B9%B3%E5%8F%B0%202.0%20%E5%BC%80%E5%8F%91%20Playbook/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(6)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B9%B3%E5%8F%B0%202.0%20%E5%BC%80%E5%8F%91%20Playbook.md)
- [7. 管理内容集合和执行环境](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(7)%20-%20%E7%AE%A1%E7%90%86%E5%86%85%E5%AE%B9%E9%9B%86%E5%90%88%E5%92%8C%E6%89%A7%E8%A1%8C%E7%8E%AF%E5%A2%83/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(7)%20-%20%E7%AE%A1%E7%90%86%E5%86%85%E5%AE%B9%E9%9B%86%E5%90%88%E5%92%8C%E6%89%A7%E8%A1%8C%E7%8E%AF%E5%A2%83.md)
- [8. 使用自动化控制器运行 Playbook](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(8)%20-%20%E4%BD%BF%E7%94%A8%E8%87%AA%E5%8A%A8%E5%8C%96%E6%8E%A7%E5%88%B6%E5%99%A8%E8%BF%90%E8%A1%8C%20Playbook/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(8)%20-%20%E4%BD%BF%E7%94%A8%E8%87%AA%E5%8A%A8%E5%8C%96%E6%8E%A7%E5%88%B6%E5%99%A8%E8%BF%90%E8%A1%8C%20Playbook.md)
- [9. 使用 Ansible 配置设置](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(9)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20%E9%85%8D%E7%BD%AE%E8%AE%BE%E7%BD%AE/Ansible%20%E8%87%AA%E5%8A%A8%E5%8C%96%E8%BF%9B%E9%98%B6%E5%AE%9E%E8%B7%B5%20(9)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20%E9%85%8D%E7%BD%AE%E8%AE%BE%E7%BD%AE.md)

### 15.3 Ansible Tower 自动化实践

- [1. Red Hat Ansible Tower 架构与部署配置](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(1)%20-%20Red%20Hat%20Ansible%20Tower%20%E6%9E%B6%E6%9E%84%E4%B8%8E%E9%83%A8%E7%BD%B2%E9%85%8D%E7%BD%AE/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(1)%20-%20Red%20Hat%20Ansible%20Tower%20%E6%9E%B6%E6%9E%84%E4%B8%8E%E9%83%A8%E7%BD%B2%E9%85%8D%E7%BD%AE.md)
- [2. 使用用户和团队管理访问权限 (1)](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(2)%20-%20%E4%BD%BF%E7%94%A8%E7%94%A8%E6%88%B7%E5%92%8C%E5%9B%A2%E9%98%9F%E7%AE%A1%E7%90%86%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90%20(1)/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(2)%20-%20%E4%BD%BF%E7%94%A8%E7%94%A8%E6%88%B7%E5%92%8C%E5%9B%A2%E9%98%9F%E7%AE%A1%E7%90%86%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90%20(1).md)
- [3. 使用用户和团队管理访问权限 (2)](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(2)%20-%20%E4%BD%BF%E7%94%A8%E7%94%A8%E6%88%B7%E5%92%8C%E5%9B%A2%E9%98%9F%E7%AE%A1%E7%90%86%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90%20(2).pdf)
- [4. 管理清单与凭据](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(3)%20-%20%E7%AE%A1%E7%90%86%E6%B8%85%E5%8D%95%E4%B8%8E%E5%87%AD%E6%8D%AE.pdf)
- [5. 管理项目和启动 Ansible 作业](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(4)%20-%20%E7%AE%A1%E7%90%86%E9%A1%B9%E7%9B%AE%E5%92%8C%E5%90%AF%E5%8A%A8%20Ansible%20%E4%BD%9C%E4%B8%9A.pdf)
- [6. 构建高级作业工作流](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(5)%20-%20%E6%9E%84%E5%BB%BA%E9%AB%98%E7%BA%A7%E4%BD%9C%E4%B8%9A%E5%B7%A5%E4%BD%9C%E6%B5%81.pdf)
- [7. 使用 Ansible 与 API 通信](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(6)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%E4%B8%8E%20API%20%E9%80%9A%E4%BF%A1/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(6)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%E4%B8%8E%20API%20%E9%80%9A%E4%BF%A1.md)
- [8. 使用 Ansible Tower 创建简单的 CI/CD 管道](https://github.com/Alberthua-Perl/tech-docs/blob/master/Ansible%20%E8%BF%9B%E9%98%B6%E4%B9%8B%E8%B7%AF/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(7)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20Tower%20%E5%88%9B%E5%BB%BA%E7%AE%80%E5%8D%95%E7%9A%84%20CICD%20%E7%AE%A1%E9%81%93/Ansible%20Tower%20%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AE%9E%E8%B7%B5%20(7)%20-%20%E4%BD%BF%E7%94%A8%20Ansible%20Tower%20%E5%88%9B%E5%BB%BA%E7%AE%80%E5%8D%95%E7%9A%84%20CICD%20%E7%AE%A1%E9%81%93.md)
