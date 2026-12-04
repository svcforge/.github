# Service Forge

**用 Go 构建 gRPC 服务，并通过独立网关对外提供 HTTP API。**

Service Forge 把服务框架和网关拆成两个独立项目。你可以只用框架搭建服务，也可以单独部署网关代理已有的 HTTP 或 gRPC 上游。两个项目均采用 **Apache-2.0** 协议。

| 项目 | 用来做什么 |
| --- | --- |
| [service-forge](https://github.com/svcforge/service-forge) | Go 服务框架和 CLI，提供项目模板、protobuf 代码生成、模块生命周期和可替换的基础设施适配器。 |
| [svcforge-gateway](https://github.com/svcforge/svcforge-gateway) | 独立 API 网关，提供 HTTP 反向代理、HTTP/JSON 转 gRPC、SSE 和 WebSocket。 |

## 从这里开始

- **搭建新服务**：[安装 CLI](https://github.com/svcforge/service-forge#install-the-cli)并[创建项目](https://github.com/svcforge/service-forge#create-a-project)。
- **单独试网关**：[Docker Compose 示例](https://github.com/svcforge/svcforge-gateway/tree/main/examples/docker-compose)带上 Consul 和模拟上游，不需要接业务服务。一个命令启动，再用 `smoke.sh` 验证转发。
- **试动态路由**：[从服务发布网关路由](https://github.com/svcforge/service-forge#publish-gateway-routes-from-services)。通过 `google.api.http` 声明 API，服务上线后发布到 Consul，网关加载新路由无需重启。

## 网关能力

- **HTTP 反向代理**：同一端点可返回 JSON 或 SSE。网关根据**上游响应的 `Content-Type`**判断是否流式转发，不依赖客户端的 `Accept` 或路由的 `stream` 开关。支持大请求和大响应流式传输。
- **gRPC 转码**：普通 RPC 暴露为 HTTP/JSON；配置了对应代理的服务端流和双向流可分别通过 SSE、WebSocket 暴露。
- **静态与动态路由**：配置文件可声明静态路由；也可从 Consul 加载服务发布的 gRPC 路由。静态部署不要求运行 Consul。
- **可选插件与治理**：访问日志、JWT、API Key、限流和 Prometheus 指标按需启用；静态 gRPC 路由可配置负载均衡、重试和熔断。

## 性能实测

2026-12-04，Apple M5 Pro / macOS arm64 同机回环，网关 `GOMAXPROCS=4`，128 个连接，每项取三轮 5 秒测试的中位数：

| 场景 | RPS | P99 |
| --- | ---: | ---: |
| svcforge HTTP/JSON → gRPC，无插件 | 124,218 | 1.93 ms |
| svcforge HTTP/JSON → gRPC，5 个插件 | 118,563 | 2.15 ms |
| grpc-gateway v2 参照 | 98,092 | 2.44 ms |
| svcforge HTTP 代理，GET 15 B，无插件 | 89,515 | 1.74 ms |

这些是测试环境的数据，不代表线上容量。完整结果、历史差异及 Linux 下的对照见[网关基准报告](https://github.com/svcforge/svcforge-gateway#performance-benchmarks)。

欢迎提交 issue、复现结果和 PR。
