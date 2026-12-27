# 协同部署说明 · NectarLink 控制面

本分支属于本地 AI 协同部署栈的一部分：

| 组件 | 角色 | 仓库 |
|---|---|---|
| **NectarLink（本仓库）** | 控制面：设备发现、E2EE QUIC、权重分发、命令下发 | `lxt234/nectarlink` |
| exo | Apple Silicon Mac 推理簇：MLX + TB5 RDMA | `lxt234/exo` |
| pexo | Linux + Android 推理簇：原生 llama.cpp RPC 分层 | `lxt234/pexo` 分支 `collab-rpc` |
| local-ai-mesh | 统一 OpenAI 兼容网关：模型聚合、路由、故障转移 | `lxt234/local-ai-mesh` |

## 本侧职责
- **设备在线与能力**：通过配对信任库、能力矩阵掌握手机与电脑的在线状态与硬件能力。
- **权重分发**：用同步文件夹 / Wi-Fi 文件传输将 GGUF（pexo）与 MLX 权重（exo）分发到各节点，可断点续传。
- **运维命令**：通过 `nectarlink-actions` / `nectarlink-mcp` 让手机下发「加载/切换模型、启停节点」指令，并作为数据采集端（照片、语音、文本）把推理输入汇入电脑。

## 边界
NectarLink 不提供模型推理或算力调度，**不参与逐层激活 / 梯度传输**；张量通信由 exo（MLX + TB5 RDMA）与 pexo（llama.cpp RPC）各自的高速链路承担。手机不能作为训练节点。

## 协同栈启动顺序
1. 安装 NectarLink 并配对，开启同步文件夹分发模型权重。
2. 分别启动 exo 簇与 pexo 簇（`collab-rpc` 分支需带 `GGML_RPC=ON` 编译的 `llama-server` / `rpc-server`）。
3. 在 `local-ai-mesh` 的 `config.json` 中配置各簇地址并启动统一网关。
