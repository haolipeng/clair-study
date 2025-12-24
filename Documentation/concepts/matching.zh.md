# 匹配

[匹配器](../reference/matcher.zh.md)节点负责将漏洞与提供的 IndexReport 进行匹配。

默认情况下，匹配器还负责保持漏洞数据库的最新状态。匹配器通常会运行一组更新器，这些更新器会定期探测其数据源以获取新内容，并在发现新漏洞时将其存储在数据库中。

匹配器 API 设计为可以频繁调用，并且在查询时始终提供最新的 VulnerabilityReport。此 VulnerabilityReport 总结了 manifest 的内容以及影响内容的任何漏洞。

请参阅我们的 [API](../howto/api.zh.md)指南，了解如何查看我们的 API 规范以及使用匹配器 API。

# 远程匹配

远程匹配器的行为与匹配器类似，不同之处在于它使用 API 调用来获取所提供 IndexReport 的漏洞数据。当无法将来自给定源的数据持久化到数据库时，远程匹配器非常有用。

`crda` 远程匹配器负责从 Red Hat Code Ready Dependency Analytics (CRDA) 获取漏洞。默认情况下，此匹配器每分钟处理 100 个请求。

可以通过请求专用 API 密钥来解除速率限制，这可以通过[此表单][CRDA-Request-Form]完成。

[CRDA-Request-Form]: https://developers.redhat.com/content-gateway/link/3872178

## 摘要

总之，你应该理解匹配器节点根据索引过程的输出提供漏洞报告。默认情况下，它还会运行后台更新器以保持漏洞数据库的最新状态。

要深入了解索引，请查看 [ClairCore 文档](https://quay.github.io/claircore/)
