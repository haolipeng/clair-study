# 构建

此仓库旨在使用熟悉的 `go build` 或 `go install` 调用进行构建。
所有二进制文件（调试工具除外）都在 `cmd` 目录下。

### 交叉编译

目前 Clair 没有任何 cgo 依赖，因此不应该有任何交叉编译问题。

## 容器

项目的 `Dockerfile` 位于仓库根目录。
**唯一上游支持的使用方式是通过 `buildctl` 使用 Buildkit。**
请参阅 `container`、`container-build`、`dist-container` 和 `dist-clairctl` make 目标以获取示例调用。
可能需要设置 `BUILDKIT_HOST` 环境变量，具体取决于 `buildkitd` 在你的环境中如何运行。
