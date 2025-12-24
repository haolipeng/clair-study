# API 定义

Clair 通过 OpenAPI 规范提供其 API 定义。你可以[在此处][openapi_v1]查看我们的 OpenAPI 规范。

OpenAPI 规范可以有多种用途：
* 为你的应用程序生成 http 客户端
* 验证从 Clair 返回的数据
* 导入到 REST 客户端，例如 [Postman](https://learning.postman.com/docs/integrations/available-integrations/working-with-openAPI/)
* 通过 [Swagger Editor](https://petstore.swagger.io/#/) 进行 API 文档编写

请参阅[测试 Clair](./testing.zh.md)以了解本地开发工具如何启动本地 swagger 编辑器。这对于实时更改规范非常方便。

请参阅 [API 参考](../reference/api.zh.md)以获取 markdown 渲染的 API 参考。

[openapi_v1]: https://github.com/quay/clair/tree/main/httptransport/api/v1
