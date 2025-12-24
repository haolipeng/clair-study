# 索引

[索引器](../reference/indexer.zh.md)服务负责"索引 manifest（清单）"。

索引涉及获取代表容器镜像的 manifest 并计算其组成部分。索引器试图发现镜像中存在哪些软件包、镜像源自哪个发行版，以及镜像中使用了哪些软件包仓库。一旦计算出这些信息，它将被持久化在 IndexReport 中。

IndexReport 是描述容器镜像内容的中间数据结构。此报告可以提供给 [匹配器](../reference/matcher.zh.md)节点进行漏洞分析。

## 内容可寻址性

ClairV4 将所有 manifest 和层视为[内容可寻址](https://en.wikipedia.org/wiki/Content-addressable_storage)。在 ClairV4 的上下文中，这意味着一旦我们索引了特定的 manifest，除非必要，否则不会再次索引它，单独的层也是如此。这可以大大减少工作量。

例如，考虑注册表中有多少镜像可能使用 "ubuntu:artful" 作为基础层。如果开发人员倾向于基于 ubuntu 构建镜像，这可能是绝大多数镜像。将层和 manifest 视为内容可寻址意味着我们只会获取和扫描一次基础层。

当然，在某些情况下 ClairV4 应该重新索引 manifest。

当内部组件（如软件包扫描器）更新时，Clair 会知道使用新的软件包扫描器执行扫描。Clair 有足够的信息来确定组件已更改，这次的 IndexReport 可能会有所不同。

客户端可以跟踪 ClairV4 的 `index_state` 端点，以了解内部组件何时更改，随后发出重新索引请求。请参阅我们的 [API](../howto/api.zh.md)指南，了解如何查看我们的 API 规范。

## 摘要

总之，你应该理解索引是 Clair 用于了解层内容的过程。

要深入了解索引，请查看 [ClairCore 文档](https://quay.github.io/claircore/)
