# 部署 Clair

Clair v4 的设计考虑了灵活的部署架构。
运营人员可以自由选择适合其用例的部署模型。

## 配置

在直接进入模型之前，重要的是要注意 Clair 设计为在所有节点类型之间使用单个配置文件。
这个设计决策使得在 Kubernetes 和 OpenShift 等系统上部署变得非常容易。

请参阅[配置参考](../reference/config.zh.md)

## 组合部署

在组合部署中，所有 Clair 进程在单个 OS 进程中运行。
这是迄今为止最容易配置的部署模型，因为它涉及的移动部件最少。

如果你计划执行 TLS 终止，仍然建议使用负载均衡器。
通常是 OpenShift route 或 Kubernetes ingress。

![组合模式单数据库部署图](./clairv4_combo_single_db.png)

在上图中，Clair 以组合模式运行并与单个数据库通信。
要配置此模式，你需要为所有节点类型提供相同的数据库，并以 **combo** 模式启动 Clair。

```
...
indexer:
    connstring: "host=clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
matcher:
    connstring: "host=clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    ...
notifier:
    connstring: "host=clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    ...
```
在此模式下，任何告知 Clair 如何与其他节点通信的配置都将被忽略；
这是不必要的，因为所有进程内通信都是直接完成的。

为了增加灵活性，还支持在组合模式下拆分数据库。

![组合模式多数据库部署图](./clairv4_combo_multi_db.png)

在上图中，Clair 以组合模式运行，但数据库负载分散在多个数据库之间。
由于 Clair 在概念上是一组微服务，即使合并到同一个 OS 进程中，其进程也不共享数据库表。

要配置此模式，你需要在配置中为每个进程提供自己的 "connstring"。
```
...
indexer:
    connstring: "host=indexer-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
matcher:
    connstring: "host=matcher-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    ...
notifier:
    connstring: "host=notifier-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    ...
```

## 分布式部署

如果你的应用程序需要非对称扩展或你预期高负载，你可能需要考虑分布式部署。

在分布式部署中，每个 Clair 进程在自己的 OS 进程中运行。
通常是 Kubernetes 或 OpenShift Pod。

在此部署模型中**必须**设置负载均衡器。
负载均衡器将在 Clair 节点之间路由流量，并通过[基于路径的路由]将 API 请求路由到正确的服务。
在 Kubernetes 或 OpenShift 部署中，这通常通过 `Service` 和 `Route` 抽象来处理。
如果在裸机上部署，则需要适当配置负载均衡器。


![分布式模式多数据库部署图](./clairv4_distributed_multi_db.png)

在上图中，负载均衡器配置为将来自客户端的流量路由到正确的服务。
此路由是基于路径的，需要第 7 层负载均衡器。
Traefik、Nginx 和 HAProxy 都能够做到这一点。
如上所述，此功能是 OpenShift 和 Kubernetes 原生的。

在此配置中，你将向每个进程提供数据库连接字符串和其依赖服务的地址。
每个 OS 进程都需要将其 "mode" CLI 标志或环境变量设置为适当的值。
请参阅[配置参考](../reference/config.zh.md)

```
...
indexer:
    connstring: "host=indexer-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
matcher:
    connstring: "host=matcher-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    indexer_addr: "indexer-service"
    ...
notifier:
    connstring: "host=notifier-clairdb user=pqgotest dbname=pqgotest sslmode=verify-full"
    indexer_addr: "indexer-service"
    matcher_addr: "matcher-service"
    ...
```

请记住，每个进程不需要一个配置文件。
进程只使用其配置模式所需的值。

## TLS 终止

建议将 TLS 终止卸载到负载均衡基础设施。
这个设计选择是由于 Kubernetes 和 OpenShift 基础设施的普遍性已经提供了此功能。

如果由于某种原因无法做到这一点，进程可以通过使用 `$.tls` 配置键来终止 TLS。
仍然需要负载均衡器。

## 磁盘使用注意事项

默认情况下，Clair 在使用时将容器层存储在 `/var/tmp` 中。
可以通过设置 `TMPDIR` 环境变量来更改此设置。
目前无法在配置文件中更改此设置。

所需的磁盘空间取决于任何特定时间正在索引的确切层，
但一个好的近似值是语料库中最大（未压缩大小）层的两倍。

## 关于路径路由的更多信息

如果你正在考虑分布式部署，你需要有关[基于路径的路由]的更多详细信息。

了解[如何在此处获取我们的 OpenAPI 规范](./api.zh.md)并启动本地开发实例的 swagger 编辑器或将规范文件加载到[在线编辑器](https://petstore.swagger.io/#/)中。

你会注意到特定的 API 路径由实现它们的服务分组。
这是你正确配置第 7 层负载均衡器的指南。

当负载均衡器遇到特定的路径前缀时，必须将这些请求发送到正确的 Clair 节点集。

例如，这是我们在本地开发环境中配置 Traefik 的方式：
```
- "traefik.enable=true"
- "traefik.http.routers.notifier.entrypoints=clair"
- "traefik.http.routers.notifier.rule=PathPrefix(`/notifier`)"
- "traefik.http.routers.notifier.service=notifier"
- "traefik.http.services.notifier.loadbalancer.server.port=6000"
```

此配置表示"采用 /notifier/ 的任何路径前缀并将它们发送到端口 6000 上的通知器服务"。

每个负载均衡器都有自己的方式来执行路径路由。
查看你选择的基础设施的文档。

[path based routing]: https://devcentral.f5.com/s/articles/the-three-http-routing-patterns-you-should-know-30764
