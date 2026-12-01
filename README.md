# C++ 高性能 HTTP 短链接服务 (cpp-url-shortener)

![C++](https://img.shields.io/badge/C++-11-blue)
![Platform](https://img.shields.io/badge/Platform-Linux-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📖 项目简介
基于 Linux `epoll` + 单 Reactor 多线程模型的高并发短链接生成与跳转服务。支持 HTTP 请求解析、MySQL 持久化存储、自定义日志系统以及静态资源访问。项目通过深度排查并发死锁与 fd 复用竞争问题，实现了高吞吐与高稳定性。

## 🛠 技术栈
- **网络层**：C++11, epoll (ET 模式), 非阻塞 I/O, 单 Reactor 模型
- **并发层**：自研线程池 (基于 std::thread, condition_variable), 读写锁 (shared_mutex)
- **数据层**：MySQL C API, 连接池管理, SQL 注入防御
- **工程化**：CMake 构建, spdlog 日志集成, GDB 多线程调试, wrk 压测

## 🧠 核心架构与难点攻坚
### 1. 网络与并发架构
- **Reactor 模型**：主线程通过 `epoll` (ET模式) 负责事件监听与分发，利用非阻塞 I/O 配合 `while` 循环读到 `EAGAIN`，彻底避免事件遗漏。
- **业务解耦**：主线程只负责收发数据，将完整的 HTTP 报文投递至自研线程池处理，避免耗时的数据库操作阻塞主事件循环。
- **TCP 粘包处理**：设计了应用层接收缓冲区，通过解析 `\r\n\r\n` 定位请求头结束，并提取 `Content-Length` 动态计算包体长度，精准解决半包/粘包问题。

### 2. GDB 深度调优实战 (Highlight)
- **排查线程池死锁**：压测初期 QPS 仅 0.4，通过 `gdb -p` 附加进程并使用 `thread apply all bt` 抓取堆栈，发现工作线程未进入死循环导致瞬间退出。修复后 QPS 提升数千倍。
- **根治 fd 复用竞争**：压测偶发 `bad file descriptor` 崩溃。通过 `catch throw` 定位到异常抛出点，分析发现是主线程与工作线程对同一 fd 的所有权混乱导致。通过将静态文件缓存至内存，并明确“已投递任务由工作线程关闭，未投递由主线程关闭”的原则，彻底根治崩溃。

### 3. 数据层与安全防护
- **持久化存储**：封装 MySQL C API，实现长链接与短码的映射。
- **安全防御**：全局使用 `mysql_real_escape_string` 对用户输入进行转义，彻底杜绝 SQL 注入攻击。

## 📈 性能压测 (wrk)
在 10 并发、持续 10s 的条件下（使用长连接优化后）：
- **QPS**：**5000+** 
- **平均延迟**：< 2ms

## 📦 编译与运行
### 依赖安装
```bash
sudo apt install libmysqlclient-dev libspdlog-dev libfmt-dev
