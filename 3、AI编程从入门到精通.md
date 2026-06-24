# `MCP`协议

## 定义

`MCP` （`Model Context Protocol`，模型上下文协议）定义了应用程序和`AI`模型之间交换上下文信息的方式。这使得开发者能够**以一致的方式将各种数据源、工具和功能连接到 `AI` 模型**（一个中间协议层），就像 `USB-C` 让不同设备能够通过相同的接口连接一样。`MCP` 的目标是创建一个通用标准，使 `AI` 应用程序的开发和集成变得更加简单和统一。

![img](https://pic4.zhimg.com/v2-3a242914e1f4958e631dd158e043b7c3_1440w.jpg)

![img](https://picx.zhimg.com/v2-9fe7fb51f264338a079a444eefa041b1_r.jpg)

## 为什么

- **生态** - `MCP` 提供很多现成的插件，你的 `AI` 可以直接使用。

- **统一性** - 不限制于特定的 `AI` 模型，任何支持 `MCP` 的模型都可以灵活切换。

- **数据安全** - 你的敏感数据留在自己的电脑上，不必全部上传。（因为我们可以自行设计接口确定传输哪些数据）

## `MCP Architecture` 解构

![img](https://pica.zhimg.com/v2-9d3681630ed930a8dc74d3b452c0cc94_1440w.jpg)

`MCP` 由三个核心组件构成：`Host`、`Client` 和 `Server`。让我们通过一个实际场景来理解这些组件如何协同工作：

- **`Host`**：`Claude Desktop` 作为 `Host`，负责接收你的提问并与 `Claude` 模型交互。

- **`Client`**：当 `Claude` 模型决定需要访问你的文件系统时，`Host` 中内置的 `MCP Client` 会被激活。这个 `Client` 负责与适当的 `MCP Server` 建立连接。

- **`Server`**：在这个例子中，文件系统 `MCP Server` 会被调用。它负责执行实际的文件扫描操作，访问你的桌面目录，并返回找到的文档列表。

整个流程是这样的：你的问题 → `Claude Desktop(Host)` → `Claude` 模型 → 需要文件信息 → `MCP Client` 连接 → 文件系统 `MCP Server` → 执行操作 → 返回结果 → `Claude` 生成回答 → 显示在 `Claude Desktop` 上。

# `SKILLS`

## 定义

**完成特定任务的标准化、可复用流程**

核心关键词：**明确输入、固定步骤、可预期输出**



