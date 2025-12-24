## 更新器

Clair 利用我们称为"更新器"的 go 包来封装获取和解析不同漏洞数据库的逻辑。更新器通常与匹配器配对，以解释任何漏洞是否以及如何与软件包相关。

运营人员可能希望减少漏洞数据库的更新频率，或者不导入他们知道不会使用的数据库中的漏洞。

### 配置

更新器可以通过配置顶部的 `updaters` 键进行配置。如果更新器在匹配器进程中自动运行（默认情况），运行更新器的周期在匹配器的配置节中配置。

#### 选择集合

可以通过 `sets` 列表选择特定的更新器集。如果不存在，将使用所有上游更新器的默认值。

```yaml
updaters:
  sets:
    - rhel
```

#### 特定更新器

特定更新器的配置可以通过在 `updaters` 对象的 `config` 成员下放置键来传递。更新器的名称可能是动态构造的；用户应该检查日志以再次确认名称。更新器期望的特定对象应该在更新器的文档中涵盖。

例如，要让 "rhel" 更新器从不同的位置获取 manifest：

```yaml
updaters:
  config:
    rhel:
      url: https://example.com/mirror/oval/PULP_MANIFEST
```

### 离线环境

为了获得额外的灵活性，Clair 支持在不同的环境中运行更新器并导入结果。这旨在支持禁止 Clair 集群直接与 Internet 通信的安装。更新过程需要安排在可以访问 Internet 的环境中调用相关的 `clairctl` 命令，根据站点策略将生成的工件跨越气隙移动，然后调用相关的 `clairctl` 命令以导入更新。

例如：

```sh
# 在工作站上运行：
clairctl export-updaters updates.json.gz
```

```sh
# 将生成的文件移动到集群可以访问的位置：
scp updates.json.gz internal-webserver:/var/www/
```

```sh
# 在集群内的 pod 中导入文件：
clairctl import-updaters http://web.svc/updates.json.gz
```

请注意，需要配置文件才能运行这些命令。

#### 配置

匹配器进程应该设置 `disable_updaters` 键以禁用自动运行的更新器。

```yaml
matcher:
  disable_updaters: true
```

## 索引器

### 配置

#### 离线环境

```yaml
indexer:
  airgap: true
```

#### 特定扫描器

```yaml
indexer:
  scanner:
    package:
      name:
        key: value
    repo:
      name:
        key: value
    dist:
      name:
        key: value
```
