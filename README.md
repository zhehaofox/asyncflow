# asyncflow

## 项目介绍

asyncflow 是一个异步任务流服务，用来创建、调度、执行和查询异步任务。项目把任务管理服务和任务执行程序拆开：服务端负责保存任务、提供接口和管理任务状态；客户端 worker 负责按任务类型拉取任务并执行具体业务逻辑。

适合用于一些不需要同步返回结果、可以后台处理的任务场景，例如消息发送、数据处理、回调补偿、失败重试等。

## 核心功能

* 创建任务：通过接口提交任务类型、任务阶段、上下文等信息。
* 查询任务：支持查询单个任务、任务列表和不同任务类型的数量。
* 任务调度：worker 按任务类型周期性拉取待处理任务。
* 并发执行：worker 拉取到任务后并发执行具体处理逻辑。
* 状态管理：支持任务待处理、处理中、成功、失败等状态流转。
* 失败重试：任务执行失败后可以按照配置进行重试和延迟调度。
* 分布式锁：worker 使用 Redis 锁控制同类型任务的并发抢占。

## 项目结构

* `flowsvr`：任务流服务，对外提供任务创建、查询、更新、注册和任务抢占接口。
* `worker`：任务执行程序，集成 `tasksdk`，用于注册任务处理器并自动调度执行任务。
* `taskutils`：公共任务工具包，包含任务常量、RPC 调用封装和任务数据模型。
* `sql`：数据库初始化脚本。
* `script`：Redis/Lua 相关脚本。

## 基本流程

1. 调用 `flowsvr` 的接口创建任务。
2. `flowsvr` 将任务信息保存到 MySQL，并使用 Redis 辅助任务调度。
3. `worker` 根据任务类型和调度配置周期性请求 `flowsvr` 抢占任务。
4. `worker` 执行业务处理逻辑，并把任务执行状态回写给 `flowsvr`。
5. 调用查询接口查看任务状态、任务列表或任务统计。

## 编译&启动

* flowsvr 执行前需要自行安装 MySQL 和 Redis。
* 提前执行 asyncflow/sql/create.sql 下面的语句，完成数据库表初始化。
* 在 asyncflow/flowsvr/src/config/config.toml 中配置服务端口、MySQL、Redis 和任务治理参数。
* 在 asyncflow/worker/src/config/config.toml 中配置 flowsvr 地址和 Redis 分布式锁地址。

### Win系统执行
* flowsvr运行
  * 切换到asyncflow/flowsvr/src目录下
  * `go run main.go test`

* worker运行
  * 切换到asyncflow/worker/src目录下
  * `go run main.go`
  
