# PageLens 模型镜像

PageLens 离线模型（Qwen3 GGUF）的 GitHub Releases 下载源，作为 HuggingFace / ModelScope 之外的第三条备用线路。

- 模型：Qwen3 系列（Apache-2.0）
- 资产：随 Release 发布，文件名与 sha256 与 pagelens 仓库 src/features/models/registry.ts 保持一致
- 用法：App 内三源并发下载，哪个源先返回数据就用哪个，其余立即取消

本仓库只存放已量化、可直接被 llama.cpp / llama.rn 加载的 GGUF 文件，不存放训练权重。
