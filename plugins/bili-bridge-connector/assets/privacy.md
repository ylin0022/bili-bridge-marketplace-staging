# Bili Bridge Connector privacy boundary

Bili Bridge Connector 与 Bili 平台不会通过 Bridge 协议接收用户本地 Skill 源码、prompt 与 Codex 对话（Codex conversation）、无关本地文件（unrelated files），除非用户主动放进 result ZIP. 主动放入 result ZIP 的文件会被上传 to the platform.

The platform necessarily receives or sees 交接与 capability 操作, 传输与网络元数据, 资料包与结果元数据, and the 精确的 result ZIP selected for submission. The source package is transferred from the platform through the Bridge protocol.

Codex/OpenAI 模型或服务处理这些本地输入时，受其自己的条款、隐私设置和数据控制约束；Connector 不保证处理仅发生在设备本地. Review those controls separately from this Bridge transport boundary.
