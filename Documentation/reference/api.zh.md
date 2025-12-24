---
title: Clair 容器分析器 v1.2.0
language_tabs:
  - python: Python
  - go: Golang
  - javascript: Javascript
language_clients:
  - python: ""
  - go: ""
  - javascript: ""
toc_footers:
  - <a href="https://quay.github.io/clair/">外部文档</a>
includes: []
search: false
highlight_theme: darkula
headingLevel: 2

---

<!-- 生成器: Widdershins v4.0.1 -->

<h1 id="clair-container-analyzer">Clair 容器分析器 v1.2.0</h1>

> 向下滚动查看代码示例、示例请求和响应。从上方的选项卡或移动导航菜单中选择代码示例的语言。

Clair 是一组协作的微服务，可以索引容器镜像的内容并将内容与已知漏洞进行匹配。

**注意：** 任何标记为"内部"的端点都是为了完整性而记录的，但被认为不受版本控制。

电子邮件: <a href="mailto:clair-devel@googlegroups.com">Clair 团队</a> 网站: <a href="http://github.com/quay/clair">Clair 团队</a>
许可证: <a href="http://www.apache.org/licenses/">Apache 许可证 2.0</a>

# 身份验证

- HTTP 身份验证，方案: bearer Clair 的身份验证方案。

这是一个使用配置的预共享密钥签名的 [JWT](https://datatracker.ietf.org/doc/html/rfc7519)，其中包含允许列表的 `iss` 声明。

<h1 id="clair-container-analyzer-indexer">索引器</h1>

索引器服务端点。

这些负责确定容器的内容。

## 索引 Manifest

<a id="opIdIndex"></a>

> 代码示例

```python
import requests
headers = {
  'Content-Type': 'application/vnd.clair.manifest.v1+json',
  'Accept': 'application/vnd.clair.index_report.v1+json'
}

r = requests.post('/indexer/api/v1/index_report', headers = headers)

print(r.json())

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/vnd.clair.manifest.v1+json"},
        "Accept": []string{"application/vnd.clair.index_report.v1+json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "/indexer/api/v1/index_report", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

```javascript
const inputBody = '{
  "hash": "sha256:fc84b5febd328eccaa913807716887b3eb5ed08bc22cc6933a9ebf82766725e3",
  "layers": [
    {
      "hash": "sha256:2f077db56abccc19f16f140f629ae98e904b4b7d563957a7fc319bd11b82ba36",
      "uri": "https://storage.example.com/blob/2f077db56abccc19f16f140f629ae98e904b4b7d563957a7fc319bd11b82ba36",
      "headers": {
        "Authoriztion": [
          "Bearer hunter2"
        ]
      }
    }
  ]
}';
const headers = {
  'Content-Type':'application/vnd.clair.manifest.v1+json',
  'Accept':'application/vnd.clair.index_report.v1+json'
};

fetch('/indexer/api/v1/index_report',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

`POST /indexer/api/v1/index_report`

通过向此端点提交 Manifest 对象，Clair 将获取层，扫描每层的内容，并提供发现的软件包、仓库和分发信息的索引。

> 主体参数

```json
{
  "hash": "sha256:fc84b5febd328eccaa913807716887b3eb5ed08bc22cc6933a9ebf82766725e3",
  "layers": [
    {
      "hash": "sha256:2f077db56abccc19f16f140f629ae98e904b4b7d563957a7fc319bd11b82ba36",
      "uri": "https://storage.example.com/blob/2f077db56abccc19f16f140f629ae98e904b4b7d563957a7fc319bd11b82ba36",
      "headers": {
        "Authoriztion": [
          "Bearer hunter2"
        ]
      }
    }
  ]
}
```

<h3 id="index-a-manifest-parameters">参数</h3>

|名称|位置|类型|必需|描述|
|---|---|---|---|---|
|body|body|[manifest](#schemamanifest)|true|要索引的 Manifest。|

> 示例响应

> 201 响应

```json
{
  "manifest_hash": null,
  "state": "string",
  "err": "string",
  "success": true,
  "packages": {},
  "distributions": {},
  "repository": {},
  "environments": {
    "property1": [],
    "property2": []
  }
}
```

<h3 id="index-a-manifest-responses">响应</h3>

|状态|含义|描述|模式|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|IndexReport 已创建。

如果只是提交 manifest 以便稍后进行漏洞报告，客户端可能希望避免读取主体。|[index_report](#schemaindex_report)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|错误请求|[error](#schemaerror)|
|412|[Precondition Failed](https://tools.ietf.org/html/rfc7232#section-4.2)|前置条件失败|None|
|415|[Unsupported Media Type](https://tools.ietf.org/html/rfc7231#section-6.5.13)|不支持的媒体类型|[error](#schemaerror)|
|default|Default|内部服务器错误|[error](#schemaerror)|

### 响应标头

|状态|标头|类型|格式|描述|
|---|---|---|---|---|
|201|Location|string||HTTP [Location 标头](https://httpwg.org/specs/rfc9110.html#field.location)|
|201|Link|string||Web 链接 [Link 标头](https://httpwg.org/specs/rfc8288.html#header)|

<aside class="warning">
要执行此操作，你必须通过以下方法之一进行身份验证：
None, PSK
</aside>

[... 由于文档长度，此处省略了其他端点，但结构类似 ...]

# 模式

<h2 id="tocS_token">token</h2>
<!-- 向后兼容 -->
<a id="schematoken"></a>
<a id="schema_token"></a>
<a id="tocStoken"></a>
<a id="tocstoken"></a>

```json
"string"

```

先前从服务获取的不透明令牌。

### 属性

|名称|类型|必需|限制|描述|
|---|---|---|---|---|
|*anonymous*|string|false|none|先前从服务获取的不透明令牌。|

[... 文档继续包含所有模式定义 ...]
