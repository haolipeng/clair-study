# 配置

## CLI 标志和环境变量

Clair 由结构化的 yaml 或 JSON[^1] 文件和可选的"合并"和"补丁"文档目录[^1]配置。每个 Clair 节点需要通过 CLI 标志或环境变量指定它将运行的模式以及配置文件的路径。

例如：
```shell
$ clair -conf ./path/to/config.yaml -mode indexer
$ clair -conf ./path/to/config.yaml -mode matcher
```

```
-mode
    （也由 CLAIR_MODE 环境变量指定）
    以下字符串之一
    设置 clair 实例将运行的模式

    "indexer"：仅运行索引器节点
    "matcher"：仅运行匹配器节点
    "notifier"：仅运行通知器节点
    "combo"：将在同一节点上运行所有服务。
-conf
    （也由 CLAIR_CONF 环境变量指定）
    Clair 配置文件的文件系统路径
```

上述示例使用相同的配置启动两个 Clair 节点。
一个将仅运行索引功能，而另一个将仅运行匹配功能。

如果需要，可以指定 Go 标准库尊重的环境变量。
一些值得注意的示例：

* `HTTP_PROXY`
* `HTTPS_PROXY`
* `SSL_CERT_DIR`

如果在 "combo" 模式下运行，你**必须**在配置中提供 `indexer`、`matcher`
和 `notifier` 配置块。

## 配置扩展

从 Clair 版本 `4.7.0` 开始，支持扩展配置文件。

给定根配置文件 `/etc/clair/config.json`，所有匹配 glob `/etc/clair/config.json.d/*.json` 和 `/etc/clair/config.json.d/*.json-patch` 的文件将在根配置文件之后按词法顺序加载。
类似地，给定 `/etc/clair/config.yaml`，所有匹配 glob `/etc/clair/config.yaml.d/*.yaml` 和 `/etc/clair/config.yaml.d/*.yaml-patch` 的文件将被加载。
仅支持扩展名 `yaml` 和 `json`，分别表示 yaml 和 JSON 格式。

扩展文件必须与根文件具有相同的扩展名和格式。
带有裸后缀的扩展文件被视为[合并文档](rfc7386)。
带有 `-patch` 后缀的扩展文件被视为[补丁文档](rfc6902)，必须包含有效的 [RFC 6902](rfc6902) 结构。
Yaml 文档必须可解析为 JSON 子集。

请注意列表周围的[合并](rfc7386)行为；补丁操作可能更合适。
`clairctl check-config` 命令可用于确保合并的配置符合预期。
此外，在最后评估的补丁文件中放置 `test` 操作（例如 `zz-validate.json-patch`）可用于让 Clair 在某些配置值不符合预期时拒绝启动。

应用程序默认值在加载配置*之后*应用，因此不会反映在 `clairctl check-config` 命令中。
该命令的输出目前也不适合用于将配置"编译"到单个文件中。

[rfc7386]: https://datatracker.ietf.org/doc/html/rfc7386
[rfc6902]: https://datatracker.ietf.org/doc/html/rfc6902

## 弃用和更改

从版本 `4.7.0` 开始，不允许未知键。
以前看起来有效并正常加载的配置现在可能导致 Clair 拒绝启动。

在版本 `4.8.0` 中，使用 Jaeger 进行跟踪提交已被弃用。
使用 Jaeger 的配置将打印警告。
在未来的版本中，使用 Jaeger 格式可能会导致错误。

## 配置参考

请参阅 [go 模块文档][godoc_config]以获取有关默认值和使用的其他文档。

[godoc_config]: https://pkg.go.dev/github.com/quay/clair/config

```
http_listen_addr: ""
introspection_addr: ""
log_level: ""
tls: {}
indexer:
    connstring: ""
    scanlock_retry: 0
    layer_scan_concurrency: 0
    migrations: false
    scanner: {}
    airgap: false
matcher:
    connstring: ""
    indexer_addr: ""
    migrations: false
    period: ""
    disable_updaters: false
    update_retention: 2
matchers:
    names: nil
    config: nil
updaters:
    sets: nil
    config: nil
notifier:
    connstring: ""
    migrations: false
    indexer_addr: ""
    matcher_addr: ""
    poll_interval: ""
    delivery_interval: ""
    disable_summary: false
    webhook: null
    amqp: null
    stomp: null
auth:
  psk: nil
trace:
    name: ""
    probability: null
    jaeger:
        agent:
            endpoint: ""
        collector:
            endpoint: ""
            username: null
            password: null
        service_name: ""
        tags: nil
        buffer_max: 0
    otlp:
	  http: {}
      grpc: {}
metrics:
    name: ""
    prometheus:
        endpoint: null
```

注意：以上仅为了完整性列出了每个键。复制粘贴上面的内容作为配置的起点将导致某些选项没有正常设置其默认值。
<!---
以下是有意省略的。有关更多信息，请参阅配置包中的注释。

# `$.tls.root_ca`
# `$.updaters.filter`
# `$.notifier.webhook.signed`
# `$.auth.keyserver`
# `$.auth.keyserver.api`
# `$.auth.keyserver.intraservice`
# `$.trace.otlp.http.client_tls`
# `$.trace.otlp.http.client_tls.root_ca`
# `$.trace.otlp.grpc.client_tls`
# `$.trace.otlp.grpc.client_tls.root_ca`
# `$.metrics.otlp.http.client_tls`
# `$.metrics.otlp.http.client_tls.root_ca`
# `$.metrics.otlp.grpc.client_tls`
# `$.metrics.otlp.grpc.client_tls.root_ca`
-->

### `$.http_listen_addr`
`<host>:<port>` 格式的字符串，其中 `<host>` 可以是空字符串。

这配置 HTTP API 的暴露位置。
请参阅 `/openapi/v1` 获取 API 规范。

### `$.introspection_addr`
`<host>:<port>` 格式的字符串，其中 `<host>` 可以是空字符串。

这配置 Clair 的指标和健康端点的暴露位置。

### `$.log_level`
设置日志级别。

以下字符串之一：
* debug-color
* debug
* info
* warn
* error
* fatal
* panic

### `$.tls`
TLS 是一个包含通过 TLS（和 HTTP/2）提供 HTTP API 的配置的映射。

#### `$.tls.cert`
要使用的 TLS 证书。必须是完整链证书，如 nginx 中那样。

#### `$.tls.key`
TLS 证书的密钥文件。不支持密钥加密。

### `$.indexer`
索引器提供 Clair 索引器节点配置。

#### `$.indexer.airgap`
禁用索引器和获取器对 Internet 的 HTTP 访问。
允许私有 IPv4 和 IPv6 地址。
数据库连接不受影响。

#### `$.indexer.connstring`
Postgres 连接字符串。

接受 url 格式（例如，
`postgres://pqgotest:password@localhost/pqgotest?sslmode=verify-full`）
或 libpq 连接字符串（例如，
`user=pqgotest dbname=pqgotest sslmode=verify-full`）。

#### `$.indexer.index_report_request_concurrency`
整数。

限制索引报告创建请求的数量。

将此设置为 0 将尝试自动调整此值。设置负值
意味着"无限"。自动调整是可用核心数的倍数。

如果超过并发性，API 将返回 429 状态代码。

#### `$.indexer.scanlock_retry`
表示秒的正整数。

并发索引器在 manifest 扫描上锁定以避免破坏。
此值调整等待的索引器轮询锁的频率。
<!--TODO：移动到异步操作模式-->

#### `$.indexer.layer_scan_concurrency`
限制并发层数量的正整数。

索引器将并发索引 Manifest 的层。
此值调整索引器将并行扫描的层数。

#### `$.indexer.migrations`
布尔值。

索引器节点是否处理对其数据库的迁移。

#### `$.indexer.scanner`
索引器配置。

扫描器允许将配置选项传递给层扫描器。
如果设计如此，扫描器将在构造时传递此配置。

#### `$.indexer.scanner.dist`
具有特定扫描器名称和任意 yaml 值的映射。

#### `$.indexer.scanner.package`
具有特定扫描器名称和任意 yaml 值的映射。

#### `$.indexer.scanner.repo`
具有特定扫描器名称和任意 yaml 值的映射。

### `$.matcher`
匹配器提供 Clair 匹配器节点配置。

#### `$.matcher.cache_age`
持续时间字符串。

控制客户端应该缓存响应的时间。

#### `$.matcher.connstring`
Postgres 连接字符串。

接受 url 格式（例如，
`postgres://pqgotest:password@localhost/pqgotest?sslmode=verify-full`）
或 libpq 连接字符串（例如，
`user=pqgotest dbname=pqgotest sslmode=verify-full`）。

#### `$.matcher.max_conn_pool`
限制数据库连接池大小的正整数。

Clair 允许自定义连接池大小。
此数字将直接设置允许同时活动的数据库连接数。

此参数将在未来版本中被忽略。
用户应该通过连接字符串配置此参数。

#### `$.matcher.indexer_addr`
`<host>:<port>` 格式的字符串，其中 `<host>` 可以是空字符串。

匹配器联系索引器以创建 VulnerabilityReport。
需要此索引器的位置。

#### `$.matcher.migrations`
布尔值。

匹配器节点是否处理对其数据库的迁移。

#### `$.matcher.period`
time.ParseDuration 可解析的字符串。

确定新安全公告更新的频率。

默认为 6 小时。

#### `$.matcher.disable_updaters`
布尔值。

是否运行后台更新。

#### `$.matcher.disable_enrichment`
布尔值。

是否丰富返回的漏洞。

#### `$.matcher.update_retention`
整数值，限制数据库中保留的更新操作数量。

设置在垃圾收集周期之间保留的更新操作数量。这应该根据数据库大小约束设置为一个安全的最大值。

默认为 10。

如果提供的值小于 0，则禁用 GC。2 是最小值，以确保可以比较更新以进行通知。

### `$.matchers`
匹配器提供内置匹配器和远程匹配器的配置。

#### `$.matchers.names`
字符串值列表，通知匹配器工厂启用的匹配器。

如果值为 nil，将运行默认匹配器列表：
* alpine-matcher
* aws-matcher
* debian-matcher
* gobin
* java-maven
* oracle
* photon
* python
* rhel
* rhel-container-matcher
* suse
* ubuntu-matcher

如果提供空列表，将不运行任何匹配器。

#### `$.matchers.config`
为特定匹配器提供配置。

以匹配器名称为键的映射，其中包含将提供给匹配器工厂构造函数的子对象。

一个假设的示例：

    config:
      python:
        ignore_vulns:
          - CVE-XYZ
          - CVE-ABC

### `$.updaters`
更新器为匹配器的更新管理器提供配置。

#### `$.updaters.sets`
字符串值列表，通知更新管理器要运行哪些更新器。

如果值为 nil（或 yaml 中的 `null`），将运行默认更新器集：
* alpine
* aws
* debian
* oracle
* osv
* photon
* rhcc
* rhel
* suse
* ubuntu

如果提供空列表，将不运行任何更新器。

#### `$.updaters.config`
为特定更新器集提供配置。

以更新器集名称为键的映射，其中包含将提供给更新器集构造函数的子对象。

一个假设的示例：

    config:
      ubuntu:
        security_tracker_url: http://security.url
        ignore_distributions:
          - cosmic

### `$.notifier`
通知器提供 Clair 通知器节点配置。

#### `$.notifier.connstring`
Postgres 连接字符串。

接受 url 格式（例如，
`postgres://pqgotest:password@localhost/pqgotest?sslmode=verify-full`）
或 libpq 连接字符串（例如，
`user=pqgotest dbname=pqgotest sslmode=verify-full`）。

#### `$.notifier.migrations`
布尔值。

通知器节点是否处理对其数据库的迁移。

#### `$.notifier.indexer_addr`
`<host>:<port>` 格式的字符串，其中 `<host>` 可以是空字符串。

通知器联系索引器以创建受漏洞影响的 manifest。
需要此索引器的位置。

#### `$.notifier.matcher_addr`
`<host>:<port>` 格式的字符串，其中 `<host>` 可以是空字符串。

通知器联系匹配器以列出更新操作并获取差异。
需要此索引器的位置。

#### `$.notifier.poll_interval`
time.ParseDuration 可解析的字符串。

通知器查询匹配器以获取更新操作的频率。

#### `$.notifier.delivery_interval`
time.ParseDuration 可解析的字符串。

通知器尝试传递已创建或先前失败的通知的频率。

#### `$.notifier.disable_summary`
布尔值。

控制是否应将通知汇总为每个 manifest 一个。

#### `$.notifier.webhook`
配置 webhook 传递的通知器。

#### `$.notifier.webhook.target`
webhook 将传递到的 URL。

#### `$.notifier.webhook.callback`
可以检索通知的回调 URL。
通知 ID 将附加到此 URL。

这通常是 clair 通知器的托管位置。

#### `$.notifier.webhook.headers`
将标头名称与值列表关联的映射。

#### `$.notifier.amqp`
配置 AMQP 传递的通知器。

注意：Clair 不会自行声明任何 AMQP 组件。所有使用交换器或队列的尝试都是被动的，并且将失败。代理管理员应该提前设置交换器和队列。

#### `$.notifier.amqp.direct`
布尔值。

如果为 true，通知器将向配置的 AMQP 代理传递单个通知（而不是回调）。

#### `$.notifier.amqp.rollup`
整数 0 或更大。

如果 `direct` 为 true，此值将通知通知器在单次直接传递中发送多少通知。例如，如果 `direct` 设置为 `true` 并且 `rollup` 设置为 `5`，通知器将在单个 json 载荷中向代理传递不超过 5 个通知。将值设置为 0 实际上将其设置为 1。

#### `$.notifier.amqp.exchange`
要连接的 AMQP 交换器。

#### `$.notifier.amqp.exchange.name`
字符串值

要连接的交换器的名称。

#### `$.notifier.amqp.exchange.type`
字符串值

交换器的类型。通常是：
* direct
* fanout
* topic
* headers

#### `$.notifier.amqp.exchange.durability`
布尔值

配置的队列是否持久。

#### `$.notifier.amqp.exchange.auto_delete`
布尔值

配置的队列是否使用 auto_delete 策略。

#### `$.notifier.amqp.routing_key`
字符串值

每个通知将发送的路由键的名称。

#### `$.notifier.amqp.callback`
URL 字符串

如果 `direct` 为 `false`，则在发送到代理的通知回调中提供此 URL。此 URL 应指向 Clair 的通知 API 端点。

#### `$.notifier.amqp.uris`
URL 字符串列表

要连接的一个或多个 AMQP 代理的列表，按优先级顺序。

#### `$.notifier.amqp.tls`
配置与 AMQP 代理的 TLS 连接。

#### `$.notifier.amqp.tls.root_ca`
字符串值

可以读取根 CA 的文件系统路径。

#### `$.notifier.amqp.tls.cert`
字符串值

可以读取 tls 证书的文件系统路径。请注意，clair 也尊重 `SSL_CERT_DIR`，如 Go `crypto/x509` 包中所述。

#### `$.notifier.amqp.tls.key`
字符串值

可以读取 TLS 私钥的文件系统路径。

#### `$.notifier.stomp`
配置 STOMP 传递的通知器。

#### `$.notifier.stomp.direct`
布尔值。

如果为 `true`，通知器将向配置的 STOMP 代理传递单个通知（而不是回调）。

#### `$.notifier.stomp.rollup`
整数 0 或更大。

如果 `direct` 为 `true`，此值将限制在单次直接传递中发送的通知数量。例如，如果 `direct` 设置为 `true` 并且 `rollup` 设置为 `5`，通知器将在单个 json 载荷中向代理传递不超过 5 个通知。将值设置为 0 实际上将其设置为 1。

#### `$.notifier.stomp.callback`
URL 字符串

如果 `direct` 为 `false`，则在发送到代理的通知回调中提供此 URL。此 URL 应指向 Clair 的通知 API 端点。

#### `$.notifier.stomp.destination`
字符串值

要将通知传递到的 STOMP 目标。

#### `$.notifier.stomp.uris`
URL 字符串列表

要按优先级顺序连接的一个或多个 STOMP 代理的列表。

#### `$.notifier.stomp.tls`
配置与 STOMP 代理的 TLS 连接。

#### `$.notifier.stomp.tls.root_ca`
字符串值

可以读取根 CA 的文件系统路径。
请注意，clair 也尊重 `SSL_CERT_DIR`，如 Go `crypto/x509` 包中所述。

#### `$.notifier.stomp.tls.cert`
字符串值

可以读取 tls 证书的文件系统路径。

#### `$.notifier.stomp.tls.key`
字符串值

可以读取 tls 私钥的文件系统路径。

#### `$.notifier.stomp.user`
配置 STOMP 代理的登录详细信息。

#### `$.notifier.stomp.user.login`
字符串值

要连接的 STOMP 登录。

#### `$.notifier.stomp.user.passcode`
字符串值

要连接的 STOMP 密码。

### `$.auth`
定义 ClairV4 的外部和内部服务基于 JWT 的身份验证。

如果定义了多个身份验证机制，Clair 将选择一个。目前，没有多个机制。

### `$.auth.psk`
定义预共享密钥身份验证。

#### `$.auth.psk.key`
字符串值

在所有签名和验证 JWT 的各方之间分发的共享 base64 编码密钥。

#### `$.auth.psk.iss`
字符串值列表

要验证的 JWT 颁发者列表。空列表将接受 JWT 声明中的任何颁发者。

### `$.trace`
定义基于 OpenTelemetry 的分布式跟踪配置。

#### `$.trace.name`
要使用的提交格式，以下之一：
- jaeger
- otlp
- sentry

#### `$.trace.probability`
浮点值

跟踪发生的概率。

### `$.trace.jaeger`
定义 Jaeger 跟踪的值。

***注意***：Jaeger 已弃用使用 `jaeger` 协议，并鼓励用户迁移到 OTLP，Jaeger 可以原生摄入 OTLP。

#### `$.trace.jaeger.agent`
定义配置传递给 Jaeger 代理的值。

#### `$.trace.jaeger.agent.endpoint`
字符串值

`<host>:<post>` 语法的地址，可以提交跟踪。

#### `$.trace.jaeger.collector`
定义配置传递给 Jaeger 收集器的值。

#### `$.trace.jaeger.collector.endpoint`
字符串值

`<host>:<post>` 语法的地址，可以提交跟踪。

#### `$.trace.jaeger.collector.username`
字符串值

#### `$.trace.jaeger.collector.password`
字符串值

#### `$.trace.jaeger.service_name`
字符串值

#### `$.trace.jaeger.tags`
字符串到字符串的映射

#### `$.trace.jaeger.buffer_max`
整数值

### `$.trace.otlp`
OTLP 跟踪的配置。

只应提供 `http` 或 `grpc` 键之一。

#### `$.trace.otlp.http`
通过 HTTP 提交的 OTLP 跟踪的配置。

##### `$.trace.otlp.http.url_path`
用于提交的请求路径。
默认为 `/v1/traces`。

##### `$.trace.otlp.http.compression`
载荷的压缩。
以下之一：
- gzip
- none

##### `$.trace.otlp.http.endpoint`
提交的 `Host:port`。默认为 `localhost:4318`。

##### `$.trace.otlp.http.headers`
提交的额外标头的键值对。

##### `$.trace.otlp.http.insecure`
使用 HTTP 而不是 HTTPS。

##### `$.trace.otlp.http.timeout`
跟踪提交的最长时间。

##### `$.trace.otlp.http.client_tls.cert`
连接的客户端证书。

##### `$.trace.otlp.http.client_tls.key`
`cert` 中指定的证书的密钥。

#### `$.trace.otlp.grpc`
通过 gRPC 提交的 OTLP 跟踪的配置。

##### `$.trace.otlp.grpc.reconnect`
设置连接尝试之间的最短时间。

##### `$.trace.otlp.grpc.service_config`
包含 JSON 格式 gRPC 服务配置的字符串。

##### `$.trace.otlp.grpc.compression`
载荷的压缩。
以下之一：
- gzip
- none

##### `$.trace.otlp.grpc.endpoint`
提交的 `Host:port`。默认为 `localhost:4317`。

##### `$.trace.otlp.grpc.headers`
提交的额外标头的键值对。

##### `$.trace.otlp.grpc.insecure`
不验证服务器证书。

##### `$.trace.otlp.grpc.timeout`
跟踪提交的最长时间。

##### `$.trace.otlp.grpc.client_tls.cert`
连接的客户端证书。

##### `$.trace.otlp.grpc.client_tls.key`
`cert` 中指定的证书的密钥。

### `$.trace.sentry`
向 Sentry 提交跟踪的配置。

这是通过 OpenTelemetry 仪器完成的，因此与其他跟踪后端或原生 Sentry 仪器相比，可能无法提供相同的结果。

没有错误提交的集成。
这意味着不支持提交跟踪的 Sentry API 替代实现（例如 [GlitchTip]）不可用。

[GlitchTip]: https://glitchtip.com/

#### `$.trace.sentry.dsn`
要使用的 Sentry DSN。
另请参阅 [`sentry-go.ClientOptions`](https://pkg.go.dev/github.com/getsentry/sentry-go#ClientOptions)。

#### `$.trace.sentry.environment`
要使用的 Sentry 环境。
另请参阅 [`sentry-go.ClientOptions`](https://pkg.go.dev/github.com/getsentry/sentry-go#ClientOptions)。

### `$.metrics`
定义基于 OpenTelemetry 的分布式跟踪配置。

#### `$.metrics.name`
字符串值

### `$.metrics.prometheus`
prometheus 指标导出器的配置。

#### `$.metrics.prometheus.endpoint`
字符串值

定义提供指标的路径。

### `$.metrics.otlp`
OTLP 指标的配置。

只应提供 `http` 或 `grpc` 键之一。

#### `$.metrics.otlp.http`
通过 HTTP 提交的 OTLP 指标的配置。

##### `$.metrics.otlp.http.url_path`
用于提交的请求路径。
默认为 `/v1/metrics`。

##### `$.metrics.otlp.http.compression`
载荷的压缩。
以下之一：
- gzip
- none

##### `$.metrics.otlp.http.endpoint`
提交的 `Host:port`。默认为 `localhost:4318`。

##### `$.metrics.otlp.http.headers`
提交的额外标头的键值对。

##### `$.metrics.otlp.http.insecure`
使用 HTTP 而不是 HTTPS。

##### `$.metrics.otlp.http.timeout`
指标提交的最长时间。

##### `$.metrics.otlp.http.client_tls.cert`
连接的客户端证书。

##### `$.metrics.otlp.http.client_tls.key`
`cert` 中指定的证书的密钥。

#### `$.metrics.otlp.grpc`
通过 gRPC 提交的 OTLP 指标的配置。

##### `$.metrics.otlp.grpc.reconnect`
设置连接尝试之间的最短时间。

##### `$.metrics.otlp.grpc.service_config`
包含 JSON 格式 gRPC 服务配置的字符串。

##### `$.metrics.otlp.grpc.compression`
载荷的压缩。
以下之一：
- gzip
- none

##### `$.metrics.otlp.grpc.endpoint`
提交的 `Host:port`。默认为 `localhost:4318`。

##### `$.metrics.otlp.grpc.headers`
提交的额外标头的键值对。

##### `$.metrics.otlp.grpc.insecure`
使用 HTTP 而不是 HTTPS。

##### `$.metrics.otlp.grpc.timeout`
指标提交的最长时间。

##### `$.metrics.otlp.grpc.client_tls.cert`
连接的客户端证书。

##### `$.metrics.otlp.grpc.client_tls.key`
`cert` 中指定的证书的密钥。

* * *

[^1]: 在版本 `4.7.0` 中添加的支持。
