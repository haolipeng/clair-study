# OpenAPI

[OpenAPI 规范]已从 `openapi.yaml` 移至 `httptransport/api/v1` 中的 `openapi.json` 和 `openapi.yaml` 文件。

这些文件是通过 `httptransport/api/openapi.zsh` 脚本从 `httptransport/api` 和 `httptransport/types` 中的文件自动生成的。此脚本需要 `zsh` 来运行，以及 `PATH` 中的 `sha256sum`、`git`、`jq`、`yq` 和 `npx` 命令。

## 修改

要修改 OpenAPI 规范，编辑相关的 `httptransport/api/*/openapi.jq` 文件（[`jq`] 脚本）或 `httptransport/api/lib/oapi.jq` 库，然后运行 `go generate ./httptransport`。

如果修改了 `httptransport/types` 中的文件，也需要运行 `go generate` 命令。

## 脚本

`openapi.zsh` 脚本的工作方式是：
- 对于 `httptransport/api` 下的每个 `v*` 目录：
  - 对于相应 `httptransport/types/v*` 目录中的所有 [JSON Schema] 文件：
    - 检查模式
    - 从相应的 `examples` 文件中提取示例
  - 合并上一步的所有文件
  - 使用 `null` 输入运行 `openapi.jq` 脚本
  - 合并前两步的输出
  - ~~验证和检查 OpenAPI 规范~~[^note]
  - 生成 `yaml` 表示
  - 以 [Etag] 格式写出 `sha256` 校验和

[^note]: OpenAPI 规范_应该_也被验证或检查，但没有已知的工具可以正确处理 JSON Schema [引用解析]。

[OpenAPI specification]: https://spec.openapis.org/oas/v3.1.0.html
[`jq`]: https://jqlang.org/manual/
[JSON Schema]: https://json-schema.org/
[Etag]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag
[reference resolution]: https://www.learnjsonschema.com/2020-12/core/ref/
