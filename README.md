# miniChat

miniChat 是一个用 C++17 编写的 Windows 局域网聊天学习项目。服务端运行在一台电脑上，其他电脑通过控制台客户端加入同一个聊天大厅。项目从本机收发一条消息开始，逐步练习 TCP、消息分帧、并发、持久化和部署。

## 第一版做到什么

- 用户能注册、登录，在公共大厅互发中文消息。
- 客户端重连后能查到离线期间的消息，服务端重启后账号和历史仍可用。
- 客户端通过 TLS 验证服务端身份，再发送账号和聊天数据。
- 一台 Windows 电脑能按文档开服，局域网内另一台电脑能连上并完成聊天演示。

## 当前进度

项目处于 **S0**，已有客户端和服务端的入口草稿。第一个小目标是补齐 CMake 配置，把两个 `main.cpp` 各自编译成一个可执行文件，并在终端看到各自的启动提示。

## 开发路线

| 阶段 | 要做的事 | 完成标志 |
| --- | --- | --- |
| S0 · 连通与分帧 | 用 CMake 构建双端，通过 WinSock 实现本机 `PING/PONG`，再加入长度前缀二进制帧 | 客户端收到对应的 `PONG`，解码器能处理半帧和一次到达的多帧，并拒绝超长帧 |
| S1 · 登录、聊天与历史 | 实现账号、公共大厅、消息追加日志和历史查询 | 两个客户端能互发消息，断线重连能补查，服务端重启后仍能查询历史 |
| S2 · 传输加密 | 用 Windows 系统 TLS 验证服务端身份，通过本地 CNG 实验学习密钥交换和加密 | 通过 TLS 跑通登录与聊天，验证客户端在身份校验失败时结束连接 |
| S3 · 开服与交付 | 增加配置、邀请注册、基础管理和部署说明 | 另一台 Windows 电脑能照文档开服，局域网双端演示通过 |

完成 S3 后，再扩展私聊和图形界面。

## S0 动手清单

- [ ] 建立两个 CMake 目标，分别生成 `minichat_server.exe` 和 `minichat_client.exe`。
- [ ] 服务端在 `127.0.0.1:8888` 监听，客户端发送 `PING` 并收到 `PONG`。
- [ ] 让客户端和服务端共用帧编解码逻辑，写清长度字段、类型、序号和字节序。
- [ ] 验证帧头或正文分段到达、多帧一次到达、非法长度，以及对端发了半帧后断开。

### 构建骨架的目录

```text
miniChat/
├── CMakeLists.txt
├── README.md
└── src/
    ├── server/
    │   └── main.cpp
    └── client/
        └── main.cpp
```

两个入口各对应一条 `add_executable`。在编写 CMake 配置时，逐级核对源文件路径和实际目录名。做到 TCP 和分帧时，再新增 `src/net/` 和 `src/protocol/` 存放两端共用的代码。

### 构建骨架的验收

工具链采用支持 C++17 的 MinGW GCC 和 CMake。两个入口和 `CMakeLists.txt` 准备好后，在仓库根目录用 PowerShell 运行以下命令。

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
.\build\minichat_server.exe
.\build\minichat_client.exe
```

两个程序都能打印自己的启动提示并退出，就完成了 S0 的第一项。`build/` 由 CMake 生成，`.gitignore` 已将它排除。

## Git 开发流程

1. 开工时用 `git status -sb` 确认当前分支和改动。
2. 完成并验证一个小目标后，用 `git add` 暂存相关文件，再用 `git diff --cached` 检查提交内容。
3. 用 `git commit` 记录本次改动。推送后在 GitHub 选中对应分支，用 `git log --oneline -1` 显示的提交号核对结果。
