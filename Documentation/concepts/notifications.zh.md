# 通知

ClairV4 实现了一个通知系统。

通知器服务将跟踪新的安全数据库更新，并在新添加或删除的漏洞影响已索引的 manifest 时通知感兴趣的客户端。

感兴趣的客户端可以通过以下机制订阅通知：
* Webhook 传递
* AMQP 传递
* STOMP 传递

通知器的配置通过 yaml 配置文件完成。

请参阅我们的[配置参考](../reference/config.zh.md)中的"Notifier"对象

## 通知

当通知器发现影响先前索引的 manifest 的新漏洞时，它将使用配置的方法发出有关新更改的通知。任何给定的通知都表示由于更改而发现的**最严重**的漏洞。这避免了为同一安全数据库更新创建大量通知。

一旦客户端收到通知，它应该向[匹配器](../reference/matcher.zh.md)发出新请求以获取最新的漏洞报告。

通知模式是以下类型的 JSON 编组形式：

```go
// Reason 表示通知的催化剂
type Reason string
const (
	Added   Reason = "added"
	Removed Reason = "removed"
	Changed Reason = "changed"
)
type Notification struct {
	ID            uuid.UUID        `json:"id"`
	Manifest      claircore.Digest `json:"manifest"`
	Reason        Reason           `json:"reason"`
	Vulnerability VulnSummary      `json:"vulnerability"`
}
type VulnSummary struct {
	Name           string                  `json:"name"`
	Description    string                  `json:"description"`
	Package        *claircore.Package      `json:"package,omitempty"`
	Distribution   *claircore.Distribution `json:"distribution,omitempty"`
	Repo           *claircore.Repository   `json:"repo,omitempty"`
	Severity       string                  `json:"severity"`
	FixedInVersion string                  `json:"fixed_in_version"`
	Links          string                  `json:"links"`
}
```

## Webhook 传递
*有关完整的配置详细信息，请参阅[配置参考](../reference/config.zh.md)中的"Notifier.Webhook"对象。*

当你为 webhook 传递配置通知器时，需要向服务提供以下信息：
* webhook 将触发的目标 URL
* 可以访问通知器的回调 URL，包括其 API 路径
    * 例如 "http://clair-notifier/notifier/api/v1/notification"

当通知器确定更新的安全数据库已更改已索引 manifest 的受影响状态时，它将向配置的目标传递以下 JSON 主体：
```json
{
  "notification_id": {uuid_string},
  "callback": {url_to_notifications}
}
```

收到后，服务器可以立即浏览回调字段中提供的 URL。

### 分页

回调字段中返回的 URL 将客户端带到分页结果。

回调端点规范如下：

```go
GET /notifier/api/v1/notification/{id}?[page_size=N][next=N]
{
  page: {
    size:    int,      // 响应中通知的最大数量
    next:   string, //  如果存在，则表示下一个要获取的 id
  }
  notifications: [ Notification… ] // 通知数组；最大长度 == page.size
}
```
GET 回调请求实现了一个简单的最低限度的分页机制。

"page_size" url 参数控制单个页面中返回的通知数量。如果未提供，则使用默认值 500。

"next" url 参数通知 Clair 返回下一组分页通知。如果未提供，则假定第 0 页。

伴随通知列表的 page 对象指定 "next" 和 "size" 字段。

页面中返回的 "next" 字段必须作为后续请求的 "next" url 参数提供，以检索下一组通知。

"size" 字段将简单地回显请求的 page_size 参数。

当向客户端提供最后一页时，返回的 "page" 数据结构将不包含 "next" 成员。

因此，以下循环对于以指定大小的页面获取通知 ID 的所有通知是有效的。

```
{ page, notifications } = http.Get("http://clairv4/notifier/api/v1/notification/{id}?page_size=1000")

while (page.Next != None) {
    { page, notifications } = http.Get("http://clairv4/notifier/api/v1/notification/{id}?next={page.Next},page_size=1000")
}
```

*注意：如果客户端指定了自定义 page_size，则必须在每个请求上指定此 page_size 才能获得准确的响应。*

### 删除通知

虽然不是强制性的，但客户端可以通过 DELETE 方法发出通知删除请求。请参阅 [API](../howto/api.zh.md)以查看删除 API。

删除通知 ID 将更快地清理通知器中的资源。否则，通知器将等待预定的时间长度，然后从其数据库中清除已传递的通知。

## AMQP 传递
*有关完整的配置详细信息，请参阅我们的[配置参考](../reference/config.zh.md)中的"Notifier.AMQP"对象。*

通知器还支持传递到 AMQP 代理。使用 AMQP 传递，你可以控制是向代理传递回调还是直接将通知传递到队列。

这允许 AMQP 使用者的开发者确定通知处理的逻辑。

请注意，AMQP 传递仅支持 AMQP 0.x 协议（例如 RabbitMQ）。如果你需要在 AMQP 1.x 消息队列上发布通知（例如 ActiveMQ），可以使用 STOMP 传递。

### 直接传递

如果通知器的配置为 AMQP 指定了 `direct: true`，通知将直接传递到配置的交换器。

当设置 `direct` 时，可以设置 `rollup` 属性以指示通知器在单个 AMQP 消息中发送最大数量的通知。这允许在消息大小和传递到队列的消息数量之间取得平衡。

## 测试和开发

当通知器检测到设置了 "NOTIFIER_TEST_MODE" 环境变量时，将启用测试模式。它可以设置为任何值，因为我们只检查它是否存在。

设置此环境变量后，通知器将开始在每个 "poll_interval" 间隔向配置的传递机制发送假通知。这为实现和测试新的或现有的传递器提供了一种简单的方法。

通知器将在此模式下运行，直到环境变量被清除并且服务重启。
