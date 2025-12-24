# 什么是 Clair

Clair 是一个用于解析镜像内容并报告影响内容的漏洞的应用程序。这是通过静态分析完成的，而非在运行时。

Clair 支持从以下官方基础镜像中提取内容并分配漏洞：
- Ubuntu
- Debian
- RHEL
- Suse
- Oracle
- Alpine
- AWS Linux
- VMWare Photon
- Python

上述列表定义了 Clair 当前的支持矩阵。

## 架构

Clair v4 利用 [ClairCore](https://quay.github.io/claircore/) 库作为其检查内容和报告漏洞的引擎。从高层次来看，你可以将 Clair 视为 ClairCore 库所提供功能的服务包装器。

![ClairV4 高级架构图](./clairv4_arch.png)

上图展示了 Clair 和 ClairCore 库之间的关注点分离。大多数涉及新发行版、漏洞源和层索引的开发将在 ClairCore 中进行。

## Clair 如何工作

Clair 的分析分为三个不同的部分。

### 索引

索引始于向 Clair 提交 Manifest（清单）。收到后，Clair 将获取层，扫描其内容，并返回一个称为 IndexReport 的中间表示。

Manifest 是 Clair 对容器镜像的表示。Clair 利用 OCI Manifest 和 Layer 是内容寻址这一事实来减少重复工作。

一旦 Manifest 被索引，IndexReport 将被持久化以供后续检索。

### 匹配

匹配是将 IndexReport 与影响该报告所代表 Manifest 的漏洞相关联的过程。

Clair 持续摄入新的安全数据，对匹配器的请求将始终为你提供 IndexReport 最新的漏洞分析。

*我们如何在 [ClairCore](https://quay.github.io/claircore/) 文档中详细介绍了索引和匹配的实现。*

### 通知

Clair 实现了一个通知服务。

当发现新漏洞时，通知器服务将确定这些漏洞是否影响任何已索引的 Manifest。通知器将根据其配置采取相应行动。

### 入门指南

此时你可能想要查看 [Clair 入门指南](./howto/getting_started.md)。
