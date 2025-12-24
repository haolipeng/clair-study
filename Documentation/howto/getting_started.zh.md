# Clair 入门指南

## 发布版本

构建 clair 所需的所有源代码都打包为存档并附加到发布版本中。
发布版本在 [github releases] 上跟踪。

发布工件还包括 clairctl 命令行工具。

[github releases]: https://github.com/quay/clair/releases

## 官方容器

Clair 官方打包并作为容器发布在 [quay.io/projectquay/clair]。
`latest` 标签跟踪 git 开发分支，版本标签从相应的发布版本构建。

[quay.io/projectquay/clair]: https://quay.io/repository/projectquay/clair

## 运行 Clair

让 Clair 运行起来用于测试目的的最简单方法是使用我们的[本地开发环境](./testing.zh.md)

如果你是喜欢亲自动手并想深入了解细节的人，请继续阅读。

## 模式

Clair 可以以多种模式运行。[索引器](../reference/indexer.zh.md)、[匹配器](../reference/matcher.zh.md)、[通知器](../reference/notifier.zh.md)或组合模式。在组合模式下，所有内容在单个 OS 进程中运行。

如果你刚刚开始使用 Clair，你最可能希望从组合模式开始，然后在熟悉之后转向分布式部署。

本操作指南将演示组合模式并介绍有关分布式部署的进一步阅读。

## Postgres

Clair 使用 PostgreSQL 进行数据持久化。支持迁移，因此你只需要将 Clair 指向一个新数据库并让它为你进行设置。

我们假设你已经设置了一个 postgres 数据库，并且可以通过以下连接字符串访问它：
`host=clair-db port=5432 user=clair dbname=clair sslmode=disable`。相应地调整你的环境。

## 以组合模式启动 Clair

此时，你应该已经从源代码构建了 Clair 或拉取了容器。无论哪种情况，我们都假设 `clair-db` 主机名将解析为你的 postgres 数据库。

*如果你正在使用容器，你可能需要配置 [docker](https://docs.docker.com/network/) 或 [podman](https://podman.io/getting-started/network.html) 网络。这超出了本操作指南的范围。*

可以在[此处](https://github.com/quay/clair/blob/main/config.yaml.sample)找到组合模式的基本配置。确保使用你的数据库设置编辑此配置，并为所有模式节将 "migrations" 设置为 `true`。在这种基本组合模式下，所有 "connstring" 字段应指向同一个数据库，任何 *_addr 字段都将被忽略。有关更多详细信息，请参阅[配置参考](../reference/config.zh.md)和[部署模型](./deployment.zh.md)

Clair 启动有 3 个要求：
* `mode` 标志或 `CLAIR_MODE` 环境变量，指定此实例将运行的模式。
* `conf` 标志或 `CLAIR_CONF` 环境变量，指定 Clair 可以找到其配置的位置。
* 提供 Clair 配置的 yaml 文档。

如果你正在运行容器，可以[挂载](https://docs.docker.com/storage/volumes/) Clair 配置并将 `CLAIR_CONF` 环境变量设置为相应的路径。
```
CLAIR_MODE=combo
CLAIR_CONF=/path/to/mounted/config.yaml
```

如果你直接运行 Clair 二进制文件，使用命令行可能最简单。
```
clair -conf "path/to/config.yaml" -mode "combo"
```

## 提交 Manifest

将 manifest 提交到运行的 Clair 的最简单方法是利用 [clairctl](../reference/clairctl.zh.md)。这是一个能够从公共存储库获取镜像 manifest 并将其提交分析的 CLI 工具。
该命令将在 Clair 容器中，但也可以通过运行以下命令在本地安装：
```
go install github.com/quay/clair/v4/cmd/clairctl@latest
```

你可以通过以下命令将 manifest 提交给 ClairV4。
```shell
$ clairctl report --host ${net_address_of_clair} ${image_tag}
```
如果你正在使用 PSK 认证（例如，在[本地开发环境](./testing.zh.md)设置中），则需要添加 `config` 标志。
```shell
$ clairctl report --config local-dev/clair/config.yaml --host ${net_address_of_clair} ${image_tag}
```
默认情况下，`clairctl` 将在 `localhost:6060` 或环境变量 `CLAIR_API` 中查找 Clair，并在 `config.yaml` 或环境变量 `CLAIR_CONF` 中查找配置。

如果一切配置正确，你应该会看到类似以下的输出，通知你影响所提供镜像的漏洞。

```shell
$ clairctl report ubuntu:focal
ubuntu:focal found bash        5.0-6ubuntu1.1         CVE-2019-18276
ubuntu:focal found libpcre3    2:8.39-12build1        CVE-2017-11164
ubuntu:focal found libpcre3    2:8.39-12build1        CVE-2019-20838
ubuntu:focal found libpcre3    2:8.39-12build1        CVE-2020-14155
ubuntu:focal found libsystemd0 245.4-4ubuntu3.2       CVE-2018-20839
ubuntu:focal found libsystemd0 245.4-4ubuntu3.2       CVE-2020-13776
ubuntu:focal found libtasn1-6  4.16.0-2               CVE-2018-1000654
ubuntu:focal found libudev1    245.4-4ubuntu3.2       CVE-2018-20839
ubuntu:focal found libudev1    245.4-4ubuntu3.2       CVE-2020-13776
ubuntu:focal found login       1:4.8.1-1ubuntu5.20.04 CVE-2013-4235
ubuntu:focal found login       1:4.8.1-1ubuntu5.20.04 CVE-2018-7169
ubuntu:focal found coreutils   8.30-3ubuntu2          CVE-2016-2781
ubuntu:focal found passwd      1:4.8.1-1ubuntu5.20.04 CVE-2013-4235
ubuntu:focal found passwd      1:4.8.1-1ubuntu5.20.04 CVE-2018-7169
ubuntu:focal found perl-base   5.30.0-9build1         CVE-2020-10543
ubuntu:focal found perl-base   5.30.0-9build1         CVE-2020-10878
ubuntu:focal found perl-base   5.30.0-9build1         CVE-2020-12723
ubuntu:focal found tar         1.30+dfsg-7            CVE-2019-9923
ubuntu:focal found dpkg        1.19.7ubuntu3          CVE-2017-8283
ubuntu:focal found gpgv        2.2.19-3ubuntu2        CVE-2019-13050
ubuntu:focal found libc-bin    2.31-0ubuntu9          CVE-2016-10228
ubuntu:focal found libc-bin    2.31-0ubuntu9          CVE-2020-6096
ubuntu:focal found libc6       2.31-0ubuntu9          CVE-2016-10228
ubuntu:focal found libc6       2.31-0ubuntu9          CVE-2020-6096
ubuntu:focal found libgcrypt20 1.8.5-5ubuntu1         CVE-2019-12904
```

要测试本地构建的镜像，你需要将它们推送到 Clair 服务和 `clairctl` 命令可以访问的注册表。
可以为此使用本地注册表，但配置的具体情况因注册表和容器运行时而异。
查阅相关文档以获取更多信息。

## 下一步

既然你已经了解了 Clair 的基本用法，可以查看我们的[部署模型](./deployment.zh.md)以了解不同的部署方式。

你可能也对 `clairctl` 如何完成这项工作感到好奇。查看我们的 [API 定义](./api.zh.md)以了解应用程序如何与 Clair 交互。
