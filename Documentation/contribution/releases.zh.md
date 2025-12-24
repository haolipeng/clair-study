# 发布

Clair 发布大约每三个月发布一次，并积极维护六个月。

这意味着错误修复应该落在 `master` 上（如果适用），然后标记为反向移植到次要版本的发布分支。此过程尚未正式化。

## 流程

### 次要版本

发布新的次要版本时，需要做两件事：创建标签和创建发布分支。可以这样做：

```sh
git tag -as v4.x.0 HEAD
git push upstream HEAD:release-4.x tag v4.x.0
```

然后，需要在 Github UI 中使用创建的标签创建一个"发布"。

### 补丁版本

补丁版本类似于次要版本，但要注意次要版本标签应该_仅_出现在发布分支上，并且不需要创建新分支。

```sh
git checkout release-4.x
git tag -as v4.x.1 HEAD
git push upstream tag v4.x.1
```

然后，需要在 Github UI 中使用创建的标签创建一个"发布"。

### 创建工件

Clair 的工件发布流程是自动化的，由 Github 中的发布驱动。

在 Github UI 中发布新发布会自动触发创建完整的源存档和容器。存档附加到发布，容器推送到 [`quay.io/projectquay/clair`](https://quay.io/repository/projectquay/clair) 仓库。

这一切都由 `.github/workflows/cut-release.yml` 中的 Github Action 提供支持。

可以使用 `make dist` 创建完整的源存档。
可以使用 `make dist-container` 创建相应的容器。
请参阅 `etc/config.mk` 以获取控制这些目标的变量的文档。
