# 测试 Clair

我们提供开发工具，以便快速在本地启动完全配置的 Clair 和 Quay 环境。
此环境可用于测试和开发 Clair 的 Quay 集成。

## 要求

### Make

Make 用于启动本地开发环境。
Make 在你可以想到的几乎每个包管理器中都 readily available。
你的工作站很可能已经有了 make。

### Podman/Docker 和 Docker Compose

目前我们的本地开发工具由 docker 和 docker-compose 支持。
Podman 从 3.0 版本开始应该可以正常工作。

Docker 版本 19.03.11 和 docker-compose 版本 1.28.6 已确认可以正常工作。
我们假设大多数最新版本运行本地开发工具不会有问题。

请参阅 [Podman 入门](https://podman.io/get-started)。

### Go 工具链

需要 Go 1.20 或更高版本。

请参阅 [安装 Golang](https://golang.org/doc/install)。

## 启动集群

```
git clone git@github.com:quay/clair.git
cd clair
docker-compose up -d
# 或：make local-dev
# 或：make local-dev-debug
# 或：make local-dev-quay
```

本地开发环境成功启动后，你可以使用以下基础设施：

- `localhost:8080`

  仪表板和调试服务 -- 有关各种服务的托管位置，请参阅 `local-dev/traefik` 中的 traefik 配置。

- `localhost:6060`

  Clair 服务。

- Quay（如果已启动）

  Quay 将在单节点本地存储配置中启动。
  将从 localhost 转发一个随机端口，请参阅 `podman port` 以了解映射。

- PostgreSQL

  PostgreSQL 将有一个从 localhost 转发到数据库服务器的随机端口。
  请参阅 `local-dev/clair/init.sql` 以了解凭据和权限，参阅 `podman port` 以了解映射。

### 调试

使用 `local-dev-debug` make 目标，运营人员可以访问更多有用的工具：

| 工具       | 描述                     | URL                                                         | 凭据                 |
| ---------- | ------------------------ | ----------------------------------------------------------- | -------------------- |
| pgAdmin    | Postgres 管理            | [localhost:8080/pgadmin](http://localhost:8080/pgadmin)     | clair@clair.com:clair |
| jaeger     | 分布式追踪               | [localhost:8080/jaeger](http://localhost:8080/jaeger)       | -                    |
| prometheus | 指标收集和查询           | [localhost:8080/prom](http://localhost:8080/prom)           | -                    |
| pyroscope  | 持续性能分析             | [localhost:8080/pyroscope](http://localhost:8080/pyroscope) | -                    |
| grafana    | 指标仪表板               | [localhost:8080/grafana](http://localhost:8080/grafana)     | admin:admin          |

## 推送到本地 Quay

如上所述，Quay 被转发到主机上的一个随机端口。
你可以连接到该端口上的服务器并创建一个帐户。
创建一个名为 `admin` 的帐户将确保你是超级用户。
需要电子邮件，但不会验证。
你还需要创建一个命名空间。

要推送到 Quay，你需要 exec 进入 skopeo 容器：

```shell
docker-compose exec -it skopeo /usr/bin/skopeo copy --dest-creds '<user>:<pass>' --dest-tls-verify=false <src> docker://clair-quay:8080/<namespace>/<repo>:<tag>
```
请注意，skopeo 期望其镜像参数采用 [`containers-transports(5)`] 格式。

[`containers-transports(5)`]: https://github.com/containers/image/blob/main/docs/containers-transports.5.md

## 查看结果

默认情况下，Quay 在给定存储库的标签页面上显示安全扫描器结果。

## 更改配置

你可能想要尝试 Clair 或 Quay 的配置。
如果是这样，可以在仓库内的 `local-dev/quay/config.yaml` 和 `local-dev/clair/config.yaml` 中找到配置文件。
对配置的任何更改都需要重新启动相关服务。
特定于 quay 的 clair 配置是自动生成的，请参阅 `Makefile`。

## 拆除环境

```
docker-compose down
```

将拆除整个环境。


## 故障排除

启动开发环境时遇到的最常见问题是端口冲突。
确保你没有其他进程监听上面概述的任何端口。

你可能面临的第二个问题是 Docker 资源设置过于受限，无法支持本地开发堆栈。
这在 Docker4Mac 上通常会出现，因为使用的是具有特定资源配置集的 VM。
请参阅 [Docker For Mac 手册](https://docs.docker.com/docker-for-mac/)以了解如何更改这些资源的说明。

如果 `docker-compose` 报告类似 `Unsupported config option for services.activemq: 'profiles'` 的错误，则 `docker-compose` 版本太旧，你需要升级。
查阅你环境的相关文档以获取说明。

最后，你可以在 [`localhost:8080/dashboard/`](http://localhost:8080/dashboard/) 查看 traefik 的 UI。
