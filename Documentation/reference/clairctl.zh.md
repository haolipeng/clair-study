# Clairctl

`clairctl` 是一个用于与 Clair 交互的命令行工具。
此 CLI 能够从大多数公共注册表（dockerhub、quay.io、Red Hat Container Catalog）生成 manifest 并将其提交给运行的 Clair 进行分析。

请注意，如果 Clair 实例配置了身份验证，提供给 `issuer` 标志的值必须在服务器接受的列表中。

```
NAME:
   clairctl - 与 clair API 交互

USAGE:
   clairctl [全局选项] 命令 [命令选项] [参数...]

VERSION:
   0.1.0

DESCRIPTION:
   clair v4 的命令行工具。

COMMANDS:
   manifest         打印命名容器的 clair manifest
   report           请求命名容器的漏洞报告
   export-updaters  运行更新器并导出结果
   import-updaters  导入更新
   help, h          显示命令列表或某个命令的帮助

GLOBAL OPTIONS:
   -D                           打印调试日志（默认：false）
   --config value, -c value     clair 配置文件（默认："config.yaml"）[$CLAIR_CONF]
   --issuer value, --iss value  进行经过身份验证的请求时使用的 jwt "issuer"（默认："clairctl"）
   --help, -h                   显示帮助（默认：false）
   --version, -v                打印版本（默认：false）
```

```
NAME:
   clairctl manifest - 打印命名容器的 clair manifest

USAGE:
   clairctl manifest [参数...]

DESCRIPTION:
   打印命名容器的 clair manifest
```

```
NAME:
   clairctl report - 请求命名容器的漏洞报告

USAGE:
   clairctl report [命令选项] 容器...

DESCRIPTION:
   请求并打印命名容器的 Clair 漏洞报告。

OPTIONS:
   --host value           clairv4 v1 API 的 URL。（默认："http://localhost:6060/"）[$CLAIR_API]
   --out value, -o value  输出格式：text、json、xml（默认：text）
```

```
NAME:
   clairctl export-updaters - 运行更新器并导出结果

USAGE:
   clairctl export-updaters [命令选项] [输出]

DESCRIPTION:
   运行配置的导出器并导出到文件。

   运行此命令需要配置文件，请参阅 'clairctl help'
   了解如何指定配置文件。

OPTIONS:
   --strict  当更新器报告错误时返回非零退出。（默认：false）
```

```
NAME:
   clairctl import-updaters - 导入更新

USAGE:
   clairctl import-updaters 输入...

DESCRIPTION:
   从文件或 HTTP URI 导入更新。

   运行此命令需要配置文件，请参阅 'clairctl help'
   了解如何指定配置文件。
```
