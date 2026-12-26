# example-mcp

基于 Spring Boot 和 Spring AI 的 MCP 示例项目，包含 4 个可独立启动的模块。项目中的订单、天气数据均为模拟数据。

## 环境准备

- JDK 17 及以上。
- 项目自带 Maven Wrapper，无需单独安装 Maven。
- 使用 `mcp-client` 需要准备 DeepSeek API Key；使用 `mcp-gateway` 需要准备 Nacos 和后端服务。

以下命令均在项目根目录执行。Windows 使用 `.\mvnw.cmd`，macOS / Linux 将其替换为 `./mvnw`。

## 模块一览

| 模块 | 默认端口 | 说明 |
| --- | --- | --- |
| [`mcp-server`](#mcp-server) | 9091 | 固定的 MCP 服务端，提供订单查询工具和天气 HTTP 接口 |
| [`mcp-client`](#mcp-client) | 9092 | MCP 客户端，接入 DeepSeek 并通过对话调用远程工具 |
| [`mcp-gateway`](#mcp-gateway) | 9090 | 通过 Nacos 聚合后端 MCP 服务，提供统一的 MCP 入口 |
| [`mcp-server-dynamic`](#mcp-server-dynamic) | 9093 | 按配置创建多个 MCP 服务，每个服务可暴露不同的工具和协议 |

## mcp-server

固定的 MCP 服务端示例：通过 Streamable HTTP 暴露订单查询工具，同时提供一个普通的天气 HTTP 接口。

```powershell
.\mvnw.cmd -pl mcp-server spring-boot:run
```

- MCP 地址：`http://localhost:9091/mcp`
- MCP 工具：`queryOrderStatus`，参数为 8 位订单号。示例：`25070601` 返回已发货，`25070602` 返回已完成，`25070603` 返回已取消。
- 天气接口：`GET http://localhost:9091/weather/temperature?cityName=北京`，返回模拟温度。该接口是普通 HTTP 接口，不是 MCP 工具。

## mcp-client

MCP 客户端示例：连接 `mcp-server`，把 MCP 工具交给 DeepSeek 模型，由模型在对话中按需调用。

1. 先启动 `mcp-server`。
2. 设置 DeepSeek API Key：

   ```powershell
   $env:DEEPSEEK_API_KEY = "你的 DeepSeek API Key"
   ```

   macOS / Linux 使用 `export DEEPSEEK_API_KEY="你的 DeepSeek API Key"`。

3. 启动客户端：

   ```powershell
   .\mvnw.cmd -pl mcp-client spring-boot:run
   ```

4. 发起对话，例如在浏览器中访问：

   `http://localhost:9092/ai/chat?message=帮我查询订单25070601的状态`

接口返回 `{"generation":"..."}`，实际回复内容由模型生成。`message` 省略时默认为 `Tell me a joke`。

默认连接配置位于 [`mcp-client/src/main/resources/application.yml`](mcp-client/src/main/resources/application.yml)：MCP 服务地址为 `http://localhost:9091/mcp`，聊天模型为 `deepseek-flash`。

## mcp-gateway

基于 Nacos 的 MCP 网关示例：发现 Nacos 中注册的后端服务，并将它们提供的工具聚合到统一的 MCP 入口。

使用前请确保：

1. 已启动 Nacos Server 3.3.0 或更高版本，其地址为 `localhost:8848`，并已创建命名空间 `mcp`。默认用户名和密码分别为 `nacos`、`123456`，如与实际环境不同请修改配置。
2. Nacos 的 `mcp` 命名空间中已有名为 `mcp-server` 和 `api-server` 的后端服务注册；它们需要是可供网关发现的 MCP 服务，或已配置 MCP 工具映射的普通服务。

启动网关：

```powershell
.\mvnw.cmd -pl mcp-gateway spring-boot:run
```

启动后可使用以下信息接入：

- MCP 地址：`http://localhost:9090/mcp`
- 传输协议：Streamable HTTP
- 配置文件：[mcp-gateway 的 application.yml](mcp-gateway/src/main/resources/application.yml)，其中包含 Nacos 连接信息、命名空间、后端服务名等配置。

将 MCP 客户端指向上述 MCP 地址即可使用网关。

> 注意：本仓库的 `mcp-server` 模块未集成 Nacos 注册，仓库中也不包含 `api-server`，因此直接启动它们不会让网关发现后端服务。使用本模块前，请先准备已在 Nacos 注册的后端服务，或自行扩展示例。

## mcp-server-dynamic

动态 MCP 服务端示例：启动时根据配置同时创建多个 MCP 服务，每个服务可以单独选择协议并暴露指定的工具。

```powershell
.\mvnw.cmd -pl mcp-server-dynamic spring-boot:run
```

默认配置提供以下两个服务：

| 服务名 | 协议 | MCP 接入地址 | 暴露的工具 |
| --- | --- | --- | --- |
| `mcp-server1` | SSE | `http://localhost:9093/mcp-server1/sse` | `queryOrderStatus`（来自 `orderService`） |
| `mcp-server2` | Streamable HTTP | `http://localhost:9093/mcp-server2/mcp` | `getTemperature`（来自 `weatherService`） |

将上面的 MCP 地址填入支持对应协议的 MCP 客户端即可使用。SSE 服务使用的消息端点为 `/mcp-server1/mcp/message`。

在 [`mcp-server-dynamic/src/main/resources/application.yml`](mcp-server-dynamic/src/main/resources/application.yml) 的 `spring.ai.mcp.server.dynamic.servers` 下增删服务即可调整暴露内容；`tool-object-names` 填写 Spring Bean 名称，`enabled: false` 可禁用某个服务。修改配置后需重启应用。
